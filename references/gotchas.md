# PhysicsCore 2D (LowLevel Physics 2D) - 실전 함정 및 디버깅 가이드

실제 프로젝트 적용 시 발견된 컴파일 오류, API 불일치, 런타임 문제와 해결 방법.

## 0. 버전 마이그레이션 (6000.5+)

### 0.1 Namespace 및 명칭 변경

Unity 6000.5부터 "Low Level Physics 2D"가 **"PhysicsCore 2D"**로 개명되었다.

```csharp
// 필수 조건부 컴파일
#if UNITY_6000_5_OR_NEWER
using Unity.U2D.Physics;
#else
using UnityEngine.LowLevelPhysics2D;
#endif
```

### 0.2 설정 에셋 이름 변경

- 6000.3~6000.4: `PhysicsLowLevelSettings2D`
- 6000.5+: `PhysicsCoreSettings2D`

코드에서 타입을 직접 참조하는 경우 조건부 컴파일 필요.

### 0.3 Extras 패키지 인터페이스 이름 변경

6.5 업데이트에서 Extras 패키지의 인터페이스/클래스명 변경:
- `ITestWorldDrawable` -> `IWorldDrawable`
- `ITestWorldTransformChanged` -> `IWorldTransformChanged`
- `TestWorldTransformMonitor` -> `WorldTransformMonitor`

기존 코드에서 이 인터페이스를 구현하고 있다면 이름 업데이트 필요.

## 1. 컴파일 오류

### 1.1 타입 이름 충돌 (CS0104 ambiguous reference)

`UnityEngine.LowLevelPhysics2D` 네임스페이스에 이미 존재하는 타입 이름을 사용자 코드에서 정의하면 CS0104 오류가 발생한다.

**충돌하는 타입 이름 (사용 금지)**:
- `PhysicsConstants` - `UnityEngine.LowLevelPhysics2D.PhysicsConstants` 존재
- `PhysicsLayers` - `UnityEngine.LowLevelPhysics2D.PhysicsLayers` 존재
- `PhysicsSettings` - 충돌 가능

**해결**: 프로젝트 전용 클래스명을 사용한다. 예: `CollisionConfig`, `GamePhysicsSetup` 등.

```csharp
// (X) 컴파일 오류 - UnityEngine.LowLevelPhysics2D.PhysicsConstants와 충돌
public static class PhysicsConstants { }

// (O) 고유한 이름 사용
public static class CollisionConfig { }
```

### 1.2 PhysicsMask.FromBitIndex 미존재 (CS0117)

`PhysicsMask`에 `FromBitIndex` 정적 메서드가 없다.

```csharp
// (X) 컴파일 오류
var mask = PhysicsMask.FromBitIndex(0);

// (O) 생성자에 비트 인덱스 배열 전달
var mask = new PhysicsMask(new[] { 0 });

// (O) 사전 정의 상수 사용
var allMask = PhysicsMask.All;
var noneMask = PhysicsMask.None;
var oneMask = PhysicsMask.One;  // 비트 0만 설정된 마스크
```

### 1.3 WorldCastRayResult 미존재 (CS0426)

`CastRay`의 반환 타입은 `NativeArray<PhysicsQuery.WorldCastResult>`이다. `WorldCastRayResult`는 존재하지 않는 타입이다. 모든 Cast 쿼리(CastRay, CastGeometry, CastShape)는 동일한 `WorldCastResult` 타입을 반환한다.

```csharp
// (X) 컴파일 오류 - WorldCastRayResult 미존재
NativeArray<PhysicsQuery.WorldCastRayResult> hits = world.CastRay(input, filter);

// (O) WorldCastResult 사용
using var hits = world.CastRay(input, filter);  // NativeArray<PhysicsQuery.WorldCastResult>
if (hits.Length > 0)
{
    PhysicsQuery.WorldCastResult hit = hits[0];
    Vector2 point = hit.point;
    Vector2 normal = hit.normal;
    float fraction = hit.fraction;
    PhysicsShape shape = hit.shape;          // shape.isValid로 유효성 확인
    PhysicsBody body = hit.shape.body;       // hit.body는 없음, shape 경유 필수
}
```

### 1.4 QueryFilter.contacts 미존재 (CS0117)

`PhysicsQuery.QueryFilter`와 `PhysicsShape.ContactFilter`는 다른 타입이다. 대상 카테고리 필드명이 다르므로 혼동 주의:

| 타입 | 소속 카테고리 | 대상 카테고리 |
|------|---|---|
| `PhysicsShape.ContactFilter` | `categories` | `contacts` |
| `PhysicsQuery.QueryFilter` | `categories` | **`hitCategories`** |

```csharp
// (X) 컴파일 오류 - QueryFilter에 contacts 없음
var filter = new PhysicsQuery.QueryFilter { categories = mask, contacts = PhysicsMask.All };

// (O) hitCategories 사용
var filter = new PhysicsQuery.QueryFilter { categories = mask, hitCategories = PhysicsMask.All };

// PhysicsShape.ContactFilter는 contacts 사용 (다른 타입)
var contactFilter = new PhysicsShape.ContactFilter { categories = mask, contacts = PhysicsMask.All };
```

### 1.5 WorldOverlapResult에 body 프로퍼티 없음 (CS1061)

`OverlapGeometry` 등 Overlap 쿼리의 반환 타입은 `NativeArray<PhysicsQuery.WorldOverlapResult>`이다. `WorldOverlapResult`에는 `shape` 프로퍼티만 존재하며, `body`에 접근하려면 `result.shape.body`를 사용해야 한다.

```csharp
// (X) 컴파일 오류 - WorldOverlapResult에 body 없음
var body = results[i].body;

// (O) shape을 거쳐 body에 접근
var result = results[i];
if (!result.isValid) continue;
var shape = result.shape;
var body = shape.body;
```

### 1.6 OverlapGeometry에 PhysicsTransform 오버로드 없음 (CS1501)

`OverlapGeometry`는 `(geometry, filter, allocator)` 시그니처만 존재한다. PhysicsTransform을 별도 인자로 전달하는 오버로드는 없다. 위치 지정은 geometry의 center 필드를 사용한다.

```csharp
// (X) 컴파일 오류 - 4-arg 오버로드 없음
world.OverlapGeometry(circle, transform, filter, allocator);

// (O) geometry의 center로 위치 지정
var circle = new CircleGeometry { center = worldPosition, radius = 0.5f };
using var results = world.OverlapGeometry(circle, filter, Allocator.Temp);
```

### 1.7 Allocator 매개변수

쿼리 메서드의 일부 오버로드는 `Allocator` 매개변수를 요구한다. `Allocator.Temp`를 사용하고 `using Unity.Collections;`를 추가한다.

```csharp
using Unity.Collections;

// Allocator 명시
using var results = world.OverlapGeometry(
    circle, PhysicsQuery.QueryFilter.Everything, Allocator.Temp);
```

### 1.8 PhysicsWorld에 bodyCount/shapeCount 없음

`PhysicsWorld`에 `bodyCount`, `shapeCount` 프로퍼티가 존재하지 않는다. 월드 상태 확인이 필요하면 디버그 드로잉이나 쿼리 결과로 간접 확인한다.

## 2. 런타임 문제

### 2.1 OverlapGeometry가 Shape을 감지하지 못함 (가장 흔한 문제)

**원인**: `PhysicsShapeDefinition`의 `contactFilter.contacts`를 `PhysicsMask.None`으로 설정하면 쿼리에서 해당 Shape이 감지되지 않는다.

```csharp
// (X) contacts=None이면 쿼리에서 감지 불가
var shapeDef = new PhysicsShapeDefinition
{
    contactFilter = new PhysicsShape.ContactFilter
    {
        categories = myMask,
        contacts = PhysicsMask.None  // 쿼리 감지 차단!
    }
};

// (O) defaultDefinition 사용 (contacts=All이 기본값)
var shapeDef = PhysicsShapeDefinition.defaultDefinition;

// (O) 또는 contacts를 명시적으로 All로 설정
var shapeDef = new PhysicsShapeDefinition
{
    contactFilter = new PhysicsShape.ContactFilter
    {
        categories = myMask,
        contacts = PhysicsMask.All
    }
};
```

**핵심 규칙**: Shape이 물리 쿼리(OverlapGeometry, OverlapPoint, CastRay 등)에 감지되려면 `contactFilter.contacts`가 `PhysicsMask.None`이 아니어야 한다. 쿼리 전용 Shape이라도 `PhysicsShapeDefinition.defaultDefinition`을 사용하는 것이 안전하다.

### 2.2 OverlapGeometry의 geometry center는 월드 좌표

`OverlapGeometry`에 전달하는 geometry의 `center` 필드는 월드 좌표로 해석된다. 별도의 PhysicsTransform 인자가 없으므로 center에 월드 위치를 직접 설정한다.

```csharp
var pos = (Vector2)transform.position;
var circle = new CircleGeometry { center = pos, radius = 0.5f };
using var results = world.OverlapGeometry(
    circle, PhysicsQuery.QueryFilter.Everything, Allocator.Temp);
```

### 2.3 PhysicsUserData 매핑

`PhysicsUserData`의 object 슬롯 필드명은 `objectValue`이다.

```csharp
// 저장
body.userData = new PhysicsUserData { objectValue = myMonoBehaviour };

// 조회
var result = results[i];
var obj = result.shape.body.userData.objectValue as MyComponent;
```

### 2.4 PhysicsBody Definition은 defaultDefinition 기반으로 생성

`new PhysicsBodyDefinition { ... }` 대신 `PhysicsBodyDefinition.defaultDefinition`을 복사한 후 필요한 필드만 변경한다. 기본 초기화 없이 직접 생성하면 일부 필드가 0/null이 되어 예상치 못한 동작이 발생할 수 있다.

```csharp
// (O) 권장 패턴
var bodyDef = PhysicsBodyDefinition.defaultDefinition;
bodyDef.type = PhysicsBody.BodyType.Kinematic;
bodyDef.position = worldPos;
var body = world.CreateBody(bodyDef);
```

## 3. Unity 에디터 관련

### 3.1 파일 이름 변경 시 .meta 불일치

Unity 에디터 외부(터미널, IDE)에서 스크립트 파일을 `mv`로 이름 변경하면 Unity AssetDatabase가 구 파일 참조를 유지하여 CS2001 오류가 발생한다.

**해결**:
1. `Library/ScriptAssemblies` 삭제 후 Unity 재시작
2. 또는 Unity 에디터 내에서 파일 이름 변경 수행

### 3.2 LowLevel Settings 에셋 필수

`PhysicsWorld.defaultWorld`를 사용하려면 Physics LowLevel Settings 에셋이 반드시 생성 및 할당되어 있어야 한다.

1. `Assets > Create > 2D > Physics LowLevel Settings`
2. `Edit > Project Settings > Physics 2D > Low Level`에서 할당

## 4. 디버깅 방법론

### 4.1 단계별 진단 절차

물리 충돌이 작동하지 않을 때 다음 순서로 진단:

**Step 1 - Body 생성 확인**
```csharp
Debug.Log($"body.isValid={body.isValid}, pos={body.position}");
```

**Step 2 - 대형 반경 쿼리로 Shape 존재 확인**
```csharp
var bigCircle = new CircleGeometry { radius = 100f };
using var diag = world.OverlapGeometry(
    bigCircle, PhysicsQuery.QueryFilter.Everything, Allocator.Temp);
Debug.Log($"Shapes in world: {diag.Length}");
// 0이면 Shape 생성 또는 ShapeDefinition 문제
// > 0이면 위치/반경 문제
```

**Step 3 - ShapeDefinition 점검**
- `contacts = PhysicsMask.None`이면 쿼리 감지 불가 (2.1 참조)
- `PhysicsShapeDefinition.defaultDefinition` 사용 권장

**Step 4 - 위치 확인**
- Body의 position과 쿼리 geometry의 center가 같은 좌표계인지 확인
- Body가 Kinematic이고 수동 이동이면 `body.position` 동기화 확인

### 4.2 디버그 드로잉 활용

```csharp
var world = PhysicsWorld.defaultWorld;
// 적 위치 시각화
world.DrawCircle(body.position, shapeRadius, Color.red, lifetime: 0.1f);
// 쿼리 범위 시각화
world.DrawCircle(queryCenter, queryRadius, Color.green, lifetime: 0.1f);
```

### 4.3 권장 검증 패턴

새로운 물리 기능 구현 후 최소 검증:
1. Body 생성 직후 `isValid` 확인
2. r=100 대형 쿼리로 Shape가 월드에 존재하는지 확인
3. 실제 위치에서 쿼리하여 결과 확인
4. UserData 매핑이 null이 아닌지 확인
