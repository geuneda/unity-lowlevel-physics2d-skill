---
name: unity-lowlevel-physics2d
description: Unity 6.3(6000.3) 이상에서 PhysicsCore 2D (구 LowLevel Physics 2D) API를 사용하는 코드를 작성하거나 수정할 때 사용하는 스킬. PhysicsWorld, PhysicsBody, PhysicsShape, PhysicsJoint, PhysicsQuery, 이벤트/콜백, 디버그 드로잉 등 저수준 2D 물리 시스템 구현 시 활성화한다. 'low-level physics', 'PhysicsCore 2D', '저수준 물리', 'PhysicsBody', 'PhysicsShape', 'PhysicsWorld' 등의 키워드가 포함된 요청 시 트리거된다.
---

# Unity PhysicsCore 2D (LowLevel Physics 2D)

## Version Tracking & Self-Improvement

이 스킬이 활성화될 때, 아래 프로토콜을 따라 스킬이 최신 상태인지 확인하고 필요 시 자동 업데이트한다.

### 기준 버전 (스킬 최종 동기화 시점)

- **Unity Editor**: 6000.3.11f1
- **참조 리포지토리 최신 커밋**: b7a9e45 (2026-03-16)
- **주요 패키지 버전** (PhysicsCore2D/Projects/Primer/Packages/manifest.json 기준):
  - com.unity.inputsystem: 1.19.0
  - com.unity.burst: 1.8.28
  - com.unity.collections: 2.6.4
  - com.unity.render-pipelines.universal: 17.3.0
- **참조 문서**: https://github.com/Unity-Technologies/PhysicsExamples2D/tree/master/PhysicsCore2D/Projects/Primer
- **공식 LLM 힌트**: https://github.com/Unity-Technologies/PhysicsExamples2D/blob/master/PhysicsCore2D/LLM.md

### 자기개선 프로토콜 (스킬 활성화 시 수행)

1. **리포지토리 최신 커밋 확인**: `gh api "repos/Unity-Technologies/PhysicsExamples2D/commits?path=PhysicsCore2D&per_page=5"` 실행하여 위 기준 커밋(b7a9e45) 이후 새 커밋이 있는지 확인한다.
2. **새 커밋이 없으면** 현재 스킬 내용을 그대로 사용한다.
3. **새 커밋이 있으면** 아래 순서로 변경사항을 분석한다:
   a. **버전 변경 확인**: `PhysicsCore2D/Projects/Primer/Packages/manifest.json`과 `ProjectSettings/ProjectVersion.txt`의 diff를 확인하여 패키지/에디터 버전 변경을 파악한다.
   b. **API 문서 변경 확인**: Primer 디렉토리의 `.md` 파일 변경 여부를 확인한다. 변경된 문서가 있으면 WebFetch로 최신 내용을 가져온다.
   c. **Extras 패키지 변경 확인**: `com.unity.2d.physics.extras` 하위 `.cs` 파일 변경에서 API 변경(이름 변경, 새 인터페이스 등)을 파악한다.
   d. **LLM.md 변경 확인**: 공식 LLM 힌트 문서가 업데이트되었는지 확인한다.
4. **스킬 파일 업데이트**: 발견된 변경사항을 아래 파일에 반영한다:
   - `SKILL.md`: 기준 버전 섹션의 커밋 SHA, 날짜, 패키지 버전 업데이트
   - `references/api-primer.md`: 신규/변경 API 추가
   - `references/gotchas.md`: 새로운 함정 추가
   - `references/code-examples.md`: 신규 예제 추가
   - `references/editor-setup.md`: 설정 변경사항 반영
5. **사용자 알림**: "PhysicsCore 2D 스킬을 [이전버전] -> [신규버전]으로 업데이트했습니다. 변경사항: ..."으로 보고한다.

## Overview

Unity 6000.3.0f1 이상에서 제공하는 PhysicsCore 2D API 가이드. GameObject/Component에 독립적인 핸들 기반 멀티스레드 물리 시스템으로, Box2D v3 기반의 고성능 시뮬레이션을 제공한다.

- 6000.5 이전: "Low Level Physics 2D"로 불림
- 6000.5 이후: **"PhysicsCore 2D"**로 정식 명칭 변경

## Namespace 및 이름 변경 (버전별 분기 - 필수)

모든 스크립트 파일 상단에 반드시 조건부 컴파일 적용:

```csharp
#if UNITY_6000_5_OR_NEWER
using Unity.U2D.Physics;
#else
using UnityEngine.LowLevelPhysics2D;
#endif
```

| 항목 | 6000.3 ~ 6000.4 | 6000.5+ |
|------|-----------------|---------|
| Namespace | `UnityEngine.LowLevelPhysics2D` | `Unity.U2D.Physics` |
| 명칭 | Low Level Physics 2D | PhysicsCore 2D |
| 설정 에셋 | `PhysicsLowLevelSettings2D` | `PhysicsCoreSettings2D` |
| Extras 인터페이스 | `ITestWorldDrawable` | `IWorldDrawable` |
| Extras 모니터 | `TestWorldTransformMonitor` | `WorldTransformMonitor` |

## Editor 설정 (필수 사전 작업)

1. `Assets > Create > 2D > Physics LowLevel Settings`로 Settings 에셋 생성 (6000.5+: `Physics Core Settings`)
2. `Edit > Project Settings > Physics 2D > Low Level`에 할당
3. 주요 설정: Physics Layer Names(64개), Use Full Layers, Default Definitions, Draw in Build

상세: `references/editor-setup.md`

## 핵심 아키텍처

### 핸들 기반 시스템
모든 물리 객체는 64비트 `readonly struct` 핸들. 데이터는 엔진 내부에 저장, C# 힙에 GC 부담 없음. `isValid`로 유효성 확인.

### 스레딩 모델 (WORM)
- Write-Once / Read-Many 잠금 - 쿼리는 어느 스레드에서든 병렬 호출 가능
- Create/Destroy/Batch 메서드는 메인 스레드 전용
- 월드별 독립 잠금 - 다른 월드에 대한 쓰기는 동시 가능
- `PhysicsWorld.simulationWorkers`로 월드별 워커 스레드 수 설정 (0~63)

### 메모리 관리
쿼리 결과는 `NativeArray<T>`로 반환, 반드시 Dispose 필요:
```csharp
using var results = world.OverlapPoint(point, filter);
```
할당 모드: `Allocator.Temp`(기본), `Allocator.TempJob`, `Allocator.Persistent`

이벤트는 `ReadOnlySpan<T>`으로 접근 - Dispose 불필요, 직접 메모리 접근.

### 객체 수명 계층
PhysicsWorld -> PhysicsBody -> PhysicsShape/PhysicsChain. 상위 파괴 시 하위 자동 파괴. PhysicsJoint는 연결된 어느 한쪽 Body가 파괴되면 자동 파괴.

## Inspector Authoring 패턴 (콜라이더처럼 편집)

`PhysicsBodyDefinition`, `PhysicsShapeDefinition`, 모든 Geometry 타입은 Unity 직렬화 가능 struct. public 필드 또는 `[SerializeField]`로 선언하면 **인스펙터에서 일반 Collider2D처럼 편집 가능**.

```csharp
public class LowLevelPhysicsObject : MonoBehaviour
{
    // Inspector에서 Body Type, Damping, Gravity Scale 등 편집
    public PhysicsBodyDefinition BodyDef = PhysicsBodyDefinition.defaultDefinition;

    // Inspector에서 Contact Filter, Surface Material, Density 등 편집
    public PhysicsShapeDefinition ShapeDef = PhysicsShapeDefinition.defaultDefinition;

    // Inspector에서 Center, Radius 등 편집 (Geometry 타입별 선택)
    public CircleGeometry Circle = CircleGeometry.defaultGeometry;
    // public CapsuleGeometry Capsule = CapsuleGeometry.defaultGeometry;
    // public PolygonGeometry Polygon = PolygonGeometry.defaultGeometry;

    private PhysicsBody _body;

    private void OnEnable()
    {
        var world = PhysicsWorld.defaultWorld;
        BodyDef.position = (Vector2)transform.position;
        _body = world.CreateBody(BodyDef);
        _body.CreateShape(Circle, ShapeDef);
        _body.transformObject = transform;
    }

    private void OnDisable()
    {
        if (_body.isValid) _body.Destroy();
    }
}
```

핵심 포인트:
- `PhysicsBodyDefinition`: Body Type, Constraints, Transform Write Mode, Position, Velocity, Damping, Gravity Scale, Sleep 등 모두 인스펙터 노출
- `PhysicsShapeDefinition`: Surface Material(마찰/탄성), Contact Filter(카테고리/접촉), Density, Is Trigger, Mover Data 등 인스펙터 노출
- Geometry 타입: `CircleGeometry`(center, radius), `CapsuleGeometry`(center1, center2, radius), `PolygonGeometry` 등의 모양 파라미터 인스펙터 노출
- **주의**: Body에 Shape(Geometry)가 없으면 에디터에서 모양이 보이지 않음. 반드시 Geometry와 ShapeDefinition을 함께 노출할 것

Geometry 종류: Circle, Capsule, Polygon, Segment, Chain Segment

## 디버그 드로잉

### Play Mode 자동 시각화

PhysicsCore 2D API로 생성된 Shape는 **Play Mode에서만 자동 시각화**된다. Play Mode가 아닐 때(Edit Mode)에는 Shape가 Scene 뷰에 표시되지 않는다.

Play Mode 자동 드로잉 설정:

```csharp
var world = PhysicsWorld.defaultWorld;
world.drawOptions = PhysicsWorld.DrawOptions.Bodies | PhysicsWorld.DrawOptions.Shapes;
world.drawThickness = 2f;
world.drawFillAlpha = 0.3f;
```

개별 Shape 디버그 색상: `PhysicsShapeDefinition.surfaceMaterial.customColor`로 지정.

### Edit Mode Gizmo 시각화 (필수 패턴)

Edit Mode에서 Shape 크기/위치를 확인하려면 `OnDrawGizmos`/`OnDrawGizmosSelected`로 직접 Gizmo를 그려야 한다. PhysicsCore 2D 컴포넌트를 작성할 때 **반드시 Gizmo 코드를 함께 작성**하여 에디터에서 항상 형상을 확인할 수 있도록 한다.

```csharp
#if UNITY_EDITOR
    private void OnDrawGizmosSelected()
    {
        Gizmos.color = new Color(0f, 1f, 0f, 0.4f);
        var pos = transform.position;

        // CircleGeometry
        Gizmos.DrawWireSphere(pos + (Vector3)(Vector2)_circle.center, _circle.radius);

        // CapsuleGeometry - 양 끝 원 + 연결선으로 근사 표현
        var c1 = pos + (Vector3)(Vector2)_capsule.center1;
        var c2 = pos + (Vector3)(Vector2)_capsule.center2;
        Gizmos.DrawWireSphere(c1, _capsule.radius);
        Gizmos.DrawWireSphere(c2, _capsule.radius);
        Gizmos.DrawLine(c1, c2);

        // PolygonGeometry (Box) - Gizmos.DrawWireCube 활용
        // SegmentGeometry - Gizmos.DrawLine 활용
    }
#endif
```

`#if UNITY_EDITOR`로 감싸서 빌드에 포함되지 않도록 한다.

### 빌드에서 디버그 드로잉

1. Settings 에셋의 Inspector에서 **Draw In Build** 활성화
2. Development Build로 빌드 (Compute Shader 지원 플랫폼 필요)

### 수동 런타임 드로잉

```csharp
world.DrawLine(start, end, Color.cornflowerBlue);
world.DrawCircle(center, radius, Color.forestGreen);
world.DrawPoint(position, pixelRadius, Color.gold);
world.DrawGeometry(circleGeometry, physicsTransform, Color.orchid);
world.DrawGeometry(geometry, transform, color, lifetime: 5f);
```

## Definition 패턴

모든 물리 객체는 struct Definition으로 생성 전 설정 구성:

```csharp
var bodyDef = new PhysicsBodyDefinition
{
    type = PhysicsBody.BodyType.Dynamic,
    position = new Vector2(5f, 10f)
};
var body = world.CreateBody(bodyDef);
```

- `defaultDefinition` 정적 프로퍼티 또는 `new PhysicsBodyDefinition()`으로 기본값 접근 (동일)
- struct이므로 값 복사 - 생성 후 Definition 변경은 기존 객체에 영향 없음
- 배치 생성 시 동일 Definition 재사용으로 성능 최적화
- 고빈도 호출 시 `ref`/`in` 키워드로 복사 방지

## 주요 타입 Quick Reference

### PhysicsWorld

시뮬레이션 컨테이너. `PhysicsWorld.defaultWorld`로 기본 월드 접근.

```csharp
var world = PhysicsWorld.defaultWorld;

// 커스텀 월드 (수동 시뮬레이션)
var def = new PhysicsWorldDefinition { simulationMode = SimulationMode2D.Script };
var customWorld = PhysicsWorld.Create(def);
customWorld.Simulate(Time.fixedDeltaTime);
customWorld.Destroy();
```

시뮬레이션 모드: `SimulationMode2D.FixedUpdate` / `SimulationMode2D.Update` / `SimulationMode2D.Script`

Transform Write Mode (월드 레벨): `Off` / `Fast2D` / `Slow3D` - 월드에서 Transform 쓰기를 활성화해야 개별 바디의 쓰기가 동작.

### PhysicsBody

위치, 회전, 속도를 관리하는 물리 본체.

```csharp
var body = world.CreateBody(new PhysicsBodyDefinition
{
    type = PhysicsBody.BodyType.Dynamic,
    position = new Vector2(0f, 10f),
    linearDamping = 0.1f,
    fastCollisionsAllowed = true,  // CCD 터널링 방지 (모든 바디 타입)
    fastRotationAllowed = true     // 빠른 회전 허용 (원형 셰이프 전용)
});
body.transformObject = transform;  // Transform 동기화
```

바디 타입: `PhysicsBody.BodyType.Static` / `.Dynamic` / `.Kinematic`

Transform 쓰기 모드 (바디 레벨): `PhysicsBody.TransformWriteMode.Off` / `.Current` / `.Fast2D` / `.Slow3D`

### PhysicsShape

PhysicsBody에 부착되는 충돌 영역. 5가지 지오메트리:

```csharp
// Circle
body.CreateShape(new CircleGeometry { radius = 0.5f });

// Capsule
body.CreateShape(new CapsuleGeometry { center1 = Vector2.down, center2 = Vector2.up, radius = 0.3f });

// Polygon (Box)
body.CreateShape(PolygonGeometry.CreateBox(size: Vector2.one, radius: 0f));

// Segment
body.CreateShape(new SegmentGeometry { point1 = Vector2.left, point2 = Vector2.right });

// Chain (연속 선분)
body.CreateChain(new ChainGeometry(pointsArray), new PhysicsChainDefinition { isLoop = true });
```

모든 Geometry 타입은 인스턴스 메서드 제공: `CalculateAABB()`, `CastRay()`, `CastShape()`, `ClosestPoint()`, `OverlapPoint()`, `Intersect()`, `Transform()`, `InverseTransform()`

ShapeDefinition의 핵심 설정:

```csharp
var shapeDef = new PhysicsShapeDefinition
{
    contactFilter = new PhysicsShape.ContactFilter
    {
        categories = PhysicsMask.One,       // 이 셰이프가 속한 카테고리
        contacts = PhysicsMask.All          // 접촉 허용 카테고리
    },
    surfaceMaterial = new PhysicsShape.SurfaceMaterial
    {
        bounciness = 0.8f,
        friction = 0.3f,
        rollingResistance = 0.1f,
        tangentSpeed = 0f,              // 컨베이어 벨트용
        customColor = Color.red         // 디버그 드로잉 색상
    },
    isTrigger = false,
    density = 1f
};
body.CreateShape(circleGeometry, shapeDef);
```

### PhysicsJoint

두 PhysicsBody를 연결하는 제약. 7가지 타입:

```csharp
var distDef = new PhysicsDistanceJointDefinition
{
    bodyA = body1,
    bodyB = body2,
    distance = 2f
};
world.CreateJoint(distDef);
```

조인트 타입: Distance, Fixed, Hinge, Ignore, Relative, Slider, Wheel

### PhysicsQuery

월드 내 공간 검색. 모든 쿼리는 읽기 전용, 스레드 안전:

**쿼리 결과 타입**:
- Overlap 쿼리 → `NativeArray<PhysicsQuery.WorldOverlapResult>` (프로퍼티: `shape`, `isValid`)
- Cast 쿼리 (CastRay/CastGeometry/CastShape) → `NativeArray<PhysicsQuery.WorldCastResult>` (프로퍼티: `shape`, `point`, `normal`, `fraction`)
- `WorldCastRayResult`는 존재하지 않음. 모든 Cast 쿼리는 `WorldCastResult` 통일.

```csharp
// Raycast - 반환: NativeArray<PhysicsQuery.WorldCastResult>
using var hits = world.CastRay(
    new PhysicsQuery.CastRayInput { origin = Vector2.zero, translation = Vector2.up * 10f },
    PhysicsQuery.QueryFilter.Everything);

if (hits.Length > 0)
{
    PhysicsQuery.WorldCastResult hit = hits[0];
    Debug.Log($"Point: {hit.point}, Shape valid: {hit.shape.isValid}");
}

// Overlap - 반환: NativeArray<PhysicsQuery.WorldOverlapResult>
using var overlaps = world.OverlapPoint(mousePos, PhysicsQuery.QueryFilter.Everything);

// Geometry Cast - 반환: NativeArray<PhysicsQuery.WorldCastResult>
using var swept = world.CastGeometry(geometry, castTranslation, PhysicsQuery.QueryFilter.Everything);

// CastMover (캐릭터 컨트롤러용 충돌 해결)
var moverResult = world.CastMover(moverInput);

// ShapeProxy - 기존 Shape을 쿼리 입력으로 재사용
using var proxyOverlap = world.OverlapShapeProxy(shapeProxy, filter);
using var proxyCast = world.CastShapeProxy(shapeProxy, castTranslation, filter);
```

**QueryFilter 필드** (`PhysicsShape.ContactFilter`와 다름 - 주의):

| 타입 | 소속 카테고리 | 대상 카테고리 |
|------|---|---|
| `PhysicsShape.ContactFilter` | `categories` | `contacts` |
| `PhysicsQuery.QueryFilter` | `categories` | **`hitCategories`** |

```csharp
// 커스텀 QueryFilter
var filter = new PhysicsQuery.QueryFilter
{
    categories = PhysicsMask.One,
    hitCategories = PhysicsMask.All  // contacts가 아님!
};
```

### 이벤트 및 콜백

Shape에서 이벤트 활성화 후 콜백 인터페이스 구현:

```csharp
public class MyHandler : MonoBehaviour, PhysicsCallbacks.IContactCallback
{
    void Setup(PhysicsShape shape)
    {
        shape.contactEvents = true;
        shape.callbackTarget = this;
        // 월드에서 자동 콜백 활성화
        PhysicsWorld.defaultWorld.autoContactCallbacks = true;
    }

    public void OnContactBegin2D(PhysicsEvents.ContactBeginEvent beginEvent) { }
    public void OnContactEnd2D(PhysicsEvents.ContactEndEvent endEvent) { }
}
```

콜백 인터페이스:
- `PhysicsCallbacks.IContactCallback` - `OnContactBegin2D` / `OnContactEnd2D`
- `PhysicsCallbacks.ITriggerCallback` - `OnTriggerBegin2D` / `OnTriggerEnd2D`
- `PhysicsCallbacks.IContactFilterCallback` - `OnContactFilter2D` (스레드 안전 필수, bool 반환)
- `PhysicsCallbacks.IPreSolveCallback` - 솔버 전처리
- `PhysicsCallbacks.IBodyUpdateCallback` - 바디 업데이트
- `PhysicsCallbacks.IJointThresholdCallback` - 조인트 임계값 초과

자동 콜백: `world.autoContactCallbacks`, `world.autoTriggerCallbacks` 등
수동 콜백: `world.sendContactCallbacks()`, `world.sendAllCallbacks()` 등
자동 + 수동 동시 사용 금지 (중복 콜백 발생).

### 소유권 패턴

```csharp
private PhysicsBody _body;
private int _ownerKey;

void OnEnable()
{
    _body = PhysicsWorld.defaultWorld.CreateBody();
    _ownerKey = _body.SetOwner(this);
}

void OnDisable()
{
    _body.Destroy(_ownerKey);  // ownerKey 없이 Destroy 호출 시 경고
}
```

## 유틸리티 타입

- **PhysicsTransform**: 위치(Vector2) + 회전(PhysicsRotate). `PhysicsTransform.identity`. `MultiplyTransform`, `TransformPoint`, `InverseTransformPoint`
- **PhysicsRotate**: 2D 회전 (unit Vector2). `new PhysicsRotate(PhysicsMath.ToRadians(45f))`
- **PhysicsMask**: 64비트 마스크. `PhysicsMask.All`, `.None`, `.One`. `SetBit`/`ResetBit`/`IsBitSet`/`AreBitsSet`, 비트 연산(`|`, `&`, `~`, `^`, `<<`, `>>`), `foreach` 이터레이션, `ToLayerMask()`. 커스텀: `new PhysicsMask(1, 4, 10)`
- **PhysicsUserData**: 커스텀 데이터. `objectValue`(object), `physicsMaskValue`, `floatValue`, `intValue`, `boolValue` 슬롯
- **PhysicsAABB**: AABB. `lowerBound`, `upperBound`, `center`, `extents`, `perimeter`. `Contains()`, `Overlap()`, `OverlapPoint()`, `CastRay()`, `isValid`, `Normalized()`
- **PhysicsMath**: 2D/3D 변환. `ToPosition2D`, `ToRotation2D`, `ToRadians`, `ToDegrees`, `Atan2`, `CosSin`, `SpringDamper`
- **PhysicsComposer**: boolean 연산(OR/AND/NOT/XOR)으로 지오메트리 합성
- **PhysicsDestructor**: Fragment/Slice로 지오메트리 분해

## 실전 함정 (반드시 확인)

코드 작성 전 `references/gotchas.md`를 참조하여 아래 함정을 회피한다.

### 타입 이름 충돌
네임스페이스에 `PhysicsConstants`, `PhysicsLayers` 등이 이미 존재. 사용자 클래스명으로 사용 금지.

### PhysicsMask 생성
`PhysicsMask.FromBitIndex()` 미존재. `new PhysicsMask(1, 4, 10)` 또는 `PhysicsMask.One`/`.All`/`.None` 사용.

### ShapeDefinition의 contacts 필드 (가장 흔한 런타임 문제)
`contactFilter.contacts = PhysicsMask.None`으로 설정하면 **OverlapGeometry 등 모든 쿼리에서 해당 Shape이 감지되지 않는다**. 쿼리 대상 Shape은 반드시 `contacts != None`이어야 한다. 안전하게 `PhysicsShapeDefinition.defaultDefinition` 사용 권장.

### OverlapGeometry 시그니처
`world.OverlapGeometry(geometry, filter, Allocator.Temp)` - 3개 인자. PhysicsTransform 오버로드 없음. geometry의 `center` 필드가 월드 좌표로 사용된다. `using Unity.Collections;` 필수.

### WorldOverlapResult 접근 경로
`result.shape.body` 순서로 접근. `result.body`는 존재하지 않음.

### Definition은 defaultDefinition 기반
`PhysicsBodyDefinition.defaultDefinition`과 `new PhysicsBodyDefinition()`은 동일. 다만 PhysicsLowLevelSettings2D에서 기본값을 변경한 경우, 코드에서 명시적으로 필드를 설정하지 않으면 예상과 다른 동작 발생 가능.

### TransformWriteMode 월드/바디 구분
월드 레벨(`PhysicsWorld.transformWriteMode`: Off/Fast2D/Slow3D)이 먼저 활성화되어야 바디 레벨의 Transform 쓰기가 동작한다.

## References

- `references/api-primer.md` - PhysicsWorld, Body, Shape, Joint, Query, Events, 유틸리티 상세 API
- `references/editor-setup.md` - 에디터 설정 및 Extras 패키지 상세 가이드
- `references/code-examples.md` - 실전 코드 예제 모음 (공식 Primer 기반)
- `references/gotchas.md` - **실전 함정 및 디버깅 가이드** (컴파일 오류, 런타임 문제, 단계별 진단 절차)
