# Unity Editor 설정 가이드 - PhysicsCore 2D (LowLevel Physics 2D)

## 요구 사항

- Unity 6000.3.0f1 이상 (6000.5+에서 namespace가 `Unity.U2D.Physics`로 변경)
- URP(Universal Render Pipeline) 또는 Built-in RP

## 버전별 차이 (6000.3~6000.4 vs 6000.5+)

| 항목 | 6000.3~6000.4 | 6000.5+ |
|------|--------------|---------|
| 설정 에셋 타입 | `PhysicsLowLevelSettings2D` | `PhysicsCoreSettings2D` |
| Namespace | `UnityEngine.LowLevelPhysics2D` | `Unity.U2D.Physics` |
| 메뉴 경로 | `Assets > Create > 2D > Physics LowLevel Settings` | `Assets > Create > 2D > Physics Core Settings` |
| Extras 인터페이스 | `ITestWorldDrawable`, `ITestWorldTransformChanged` | `IWorldDrawable`, `IWorldTransformChanged` |

아래 설정 단계는 6000.3~6000.4 기준이며, 6000.5+에서는 에셋/메뉴 이름이 위 표를 따른다.

## Step 1: Settings 에셋 생성

1. Project 창 우클릭 또는 상단 메뉴에서:
   - 6000.3~6000.4: `Assets > Create > 2D > Physics LowLevel Settings`
   - 6000.5+: `Assets > Create > 2D > Physics Core Settings`
2. 에셋 이름 지정 (예: `PhysicsLowLevelSettings` 또는 `PhysicsCoreSettings`)
3. 에셋이 생성되면 Inspector에서 편집 가능

## Step 2: Project Settings에 에셋 할당

1. `Edit > Project Settings` 열기
2. 좌측 패널에서 `Physics 2D` 선택
3. `Low Level` 탭 클릭
4. `Settings Asset` 프로퍼티에 Step 1에서 만든 에셋을 드래그하거나 선택

## Step 3: Settings 에셋 구성

### Physics Layer Names

- 최대 64개 물리 전용 레이어 이름 설정 가능
- `Use Full Layers` 토글: 활성화 시 전역 32비트 대신 물리 전용 64비트 레이어 사용
- 레이어 이름은 `PhysicsLayers.GetLayerMask("LayerName")`으로 코드에서 참조

### Default Definitions

Settings 에셋에서 기본 Definition 값 구성:

- **PhysicsWorldDefinition**: 기본 월드 설정 (중력, 시뮬레이션 모드, TransformPlane 등)
- **PhysicsBodyDefinition**: 바디 기본값 (타입, 감쇠, 슬립 등)
- **PhysicsShapeDefinition**: 셰이프 기본값 (밀도, 마찰, 탄성 등)

변경 후 에디터 재시작 또는 Play Mode 재진입 필요 (이미 생성된 객체에는 영향 없음).

### Draw Settings

- **Draw in Build**: Development 빌드에서 디버그 드로잉 활성화 (Compute Shader 지원 플랫폼 필요)
- Editor에서는 기본적으로 디버그 드로잉 가능

### Global Controls

- 전체 물리 시스템 동작 제어
- Player 빌드 전용 옵션

## Step 4: Extras 패키지 설치 (선택)

`com.unity.2d.physics.extras`는 에디터 내 시각적 구성을 위한 래퍼 컴포넌트 패키지.

### 설치 방법 A: 로컬 패키지

1. GitHub에서 `PhysicsCore2D/Packages/com.unity.2d.physics.extras/` 폴더 다운로드
2. 프로젝트의 `Packages/` 디렉토리에 복사
3. Unity가 자동으로 패키지 인식

### 설치 방법 B: manifest.json

`Packages/manifest.json`에 로컬 경로 추가:

```json
{
  "dependencies": {
    "com.unity.2d.physics.extras": "file:com.unity.2d.physics.extras"
  }
}
```

### Extras 패키지 제공 컴포넌트

모든 컴포넌트는 `AddComponentMenu > Physics 2D > LowLevel`에서 접근 가능.

#### 월드 & 바디
| 컴포넌트 | 메뉴 경로 | 설명 |
|---------|----------|------|
| TestWorld | Physics 2D/LowLevel/Test World | PhysicsWorld 래퍼. UseDefaultWorld 토글 |
| TestBody | Physics 2D/LowLevel/Test Body | PhysicsBody 래퍼. Definition을 Inspector에서 편집 |

#### 셰이프
| 컴포넌트 | 설명 |
|---------|------|
| TestShape | Circle, Capsule, Segment, Polygon 등 기본 지오메트리 셰이프 |
| TestOutlineShape | 아웃라인 기반 셰이프 |
| TestSpriteShape | Sprite의 물리 데이터에서 PolygonGeometry 자동 생성 |
| TestChain | 연속 선분으로 구성된 체인 |

#### 조인트
| 컴포넌트 | 설명 |
|---------|------|
| TestDistanceJoint | 거리 제약 |
| TestFixedJoint | 고정(용접) |
| TestHingeJoint | 회전 관절 |
| TestIgnoreJoint | 충돌 무시 |
| TestRelativeJoint | 상대 속도 제어 |
| TestSliderJoint | 축 방향 슬라이드 |
| TestWheelJoint | 바퀴 |

### 에디터 시각 편집

TestShape 또는 TestChain 컴포넌트가 선택되면, Scene 뷰에서 지오메트리를 직접 핸들로 편집 가능.

## Step 5: Assembly Definition 설정

LowLevel Physics 2D API를 사용하는 스크립트가 Assembly Definition을 사용하는 경우:

```json
{
  "references": [
    "Unity.U2D.Physics.Extras"
  ]
}
```

Extras 패키지 미사용 시에는 별도의 asmdef 참조 불필요 (API는 엔진에 내장).

## Step 6: Input System 패키지 (드래그 등 상호작용 시)

DragScript 등 마우스/터치 상호작용 구현 시 새 Input System 패키지 필요:

1. `Window > Package Manager`
2. `Input System` 검색 및 설치
3. `Project Settings > Player > Active Input Handling`을 `Input System Package (New)` 또는 `Both`로 설정

## 디버그 드로잉

### Play Mode 자동 시각화

LowLevel Physics2D API로 생성된 PhysicsBody + PhysicsShape는 **Play Mode에서만 자동으로 시각화**된다. Scene 뷰에서 Play Mode 진입 시 즉시 Shape 윤곽이 표시됨.

**Edit Mode에서는 자동 시각화가 동작하지 않는다.** Edit Mode에서 Shape 형상을 확인하려면 OnDrawGizmos/OnDrawGizmosSelected로 Gizmo를 직접 그려야 한다. (아래 "Edit Mode Gizmo 시각화" 섹션 참조)

### Scene 뷰 설정 (Play Mode)

기본적으로 활성화됨. PhysicsWorld의 drawOptions 프로퍼티로 표시 항목 제어:

- Bodies
- Shapes
- Joints
- AABB
- Contact Points
- 등

### Inspector에서 Draw 설정

`PhysicsWorldDefinition`을 public 필드로 노출하면 Inspector에서 Draw 관련 프로퍼티 편집 가능:

```csharp
public PhysicsWorldDefinition WorldDef = PhysicsWorldDefinition.defaultDefinition;
// Inspector에서 Draw Options, Draw Colors, Draw Fill Options, Draw Thickness 등 편집
```

또는 런타임에 코드로 설정:

```csharp
var world = PhysicsWorld.defaultWorld;
world.drawOptions = PhysicsWorld.DrawOptions.Bodies | PhysicsWorld.DrawOptions.Shapes;
world.drawThickness = 2f;
world.drawFillAlpha = 0.3f;
```

### 개별 Shape 색상

`PhysicsShapeDefinition.surfaceMaterial.customColor`로 Shape별 디버그 색상 지정:

```csharp
var shapeDef = PhysicsShapeDefinition.defaultDefinition;
var sm = shapeDef.surfaceMaterial;
sm.customColor = Color.red;
shapeDef.surfaceMaterial = sm;
```

### 수동 드로잉 API

PhysicsWorld에서 직접 드로잉 호출:

```csharp
world.DrawLine(start, end, Color.cornflowerBlue);
world.DrawCircle(center, radius, Color.forestGreen);
world.DrawPoint(position, pixelRadius, Color.gold);
world.DrawBox(physicsTransform, size, Color.cyan);
world.DrawCapsule(center1, center2, radius, Color.orchid);
world.DrawLineStrip(points, Color.red);
world.DrawTransformAxis(physicsTransform, Color.white);
world.DrawGeometry(geometry, physicsTransform, Color.blue);
world.DrawGeometry(geometry, physicsTransform, Color.blue, lifetime: 5f);
world.ClearDraw();  // 사용자 제출 드로우 초기화
```

### Edit Mode Gizmo 시각화 (필수 패턴)

Play Mode가 아닐 때는 LowLevel Physics2D의 자동 디버그 드로잉이 동작하지 않으므로, `OnDrawGizmos` 또는 `OnDrawGizmosSelected`를 구현하여 Edit Mode에서도 충돌 형상을 확인할 수 있도록 해야 한다.

LowLevel Physics2D 컴포넌트를 작성할 때 **반드시 Gizmo 코드를 함께 작성**한다.

#### Geometry 타입별 Gizmo 패턴

```csharp
#if UNITY_EDITOR
    private void OnDrawGizmosSelected()
    {
        var pos = transform.position;

        // CircleGeometry
        Gizmos.color = new Color(0f, 1f, 0f, 0.4f);
        var circleCenter = pos + (Vector3)(Vector2)_circleGeometry.center;
        Gizmos.DrawWireSphere(circleCenter, _circleGeometry.radius);
        Gizmos.color = new Color(0f, 1f, 0f, 0.1f);
        Gizmos.DrawSphere(circleCenter, _circleGeometry.radius);

        // CapsuleGeometry - 양 끝 원 + 연결선으로 근사 표현
        Gizmos.color = new Color(0f, 1f, 0f, 0.4f);
        var c1 = pos + (Vector3)(Vector2)_capsuleGeometry.center1;
        var c2 = pos + (Vector3)(Vector2)_capsuleGeometry.center2;
        Gizmos.DrawWireSphere(c1, _capsuleGeometry.radius);
        Gizmos.DrawWireSphere(c2, _capsuleGeometry.radius);
        Gizmos.DrawLine(c1, c2);

        // PolygonGeometry (Box) - DrawWireCube로 근사
        // Gizmos.DrawWireCube(pos, boxSize);

        // SegmentGeometry - DrawLine
        // Gizmos.DrawLine(pos + (Vector3)(Vector2)_segment.point1,
        //                 pos + (Vector3)(Vector2)_segment.point2);
    }
#endif
```

핵심 규칙:
- `#if UNITY_EDITOR`로 감싸서 빌드에 포함되지 않도록 한다
- Geometry 필드의 center/position에 `transform.position`을 더해 월드 좌표로 변환
- `OnDrawGizmosSelected`는 오브젝트 선택 시에만, `OnDrawGizmos`는 항상 표시
- 와이어프레임(외곽)과 반투명 채우기(내부)를 함께 그리면 가시성이 좋다

### Game 뷰 / 빌드

1. Settings 에셋(`PhysicsLowLevelSettings2D` / `PhysicsCoreSettings2D`)에서 `Draw in Build` 활성화
2. Development Build로 빌드
3. 대상 플랫폼이 Compute Shader 지원해야 함

## Inspector Authoring 패턴

### Definition/Geometry를 Inspector에서 편집

`PhysicsBodyDefinition`, `PhysicsShapeDefinition`, 모든 Geometry 타입(CircleGeometry, CapsuleGeometry 등)은 Unity 직렬화 가능 struct. public 필드로 선언하면 Inspector에서 일반 Collider2D 컴포넌트처럼 파라미터 편집 가능.

```csharp
public class MyPhysicsObject : MonoBehaviour
{
    public PhysicsBodyDefinition BodyDef = PhysicsBodyDefinition.defaultDefinition;
    public PhysicsShapeDefinition ShapeDef = PhysicsShapeDefinition.defaultDefinition;
    public CapsuleGeometry CapsuleGeom = CapsuleGeometry.defaultGeometry;

    private PhysicsBody _body;

    private void OnEnable()
    {
        var world = PhysicsWorld.defaultWorld;
        BodyDef.position = (Vector2)transform.position;
        _body = world.CreateBody(BodyDef);
        _body.CreateShape(CapsuleGeom, ShapeDef);
        _body.transformObject = transform;
    }

    private void OnDisable()
    {
        if (_body.isValid) _body.Destroy();
    }
}
```

Inspector에서 노출되는 항목:
- **BodyDef**: Body Type, Body Constraints, Transform Write Mode, Position, Rotation, Linear/Angular Velocity, Linear/Angular Damping, Gravity Scale, Sleep Threshold, Fast Rotation/Collisions Allowed, Sleeping Allowed, Awake
- **ShapeDef**: Surface Material(bounciness, friction, rollingResistance, tangentSpeed, customColor), Contact Filter(categories, contacts), Group Index, Density, Is Trigger, Trigger Events, Contact Events, Hit Events, Contact Filter Callbacks, Pre Solve Callbacks, Start Static Contacts, Start Mass Update
- **CapsuleGeom**: Center 1 (X, Y), Center 2 (X, Y), Radius

## 주의 사항

- PhysicsCore 2D (LowLevel Physics 2D)는 기존 Rigidbody2D/Collider2D/Joint2D 시스템과 **독립적**
- 동일 GameObject에 두 시스템을 혼용하지 않도록 주의
- Settings 에셋(`PhysicsLowLevelSettings2D` / `PhysicsCoreSettings2D`)은 프로젝트당 하나만 할당 가능
- Extras 패키지는 **비공식 예제용** - 프로덕션 사용 시 자체 래퍼 컴포넌트 구현 권장
- 6000.5+로 업그레이드 시 namespace, 설정 에셋 타입, Extras 인터페이스명 변경 확인 필수 (상단 버전별 차이 표 참조)
