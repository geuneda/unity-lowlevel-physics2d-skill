# PhysicsCore 2D (LowLevel Physics 2D) - API Primer

## PhysicsWorld 상세

### 생성 및 수명

```csharp
// 기본 월드 접근
var world = PhysicsWorld.defaultWorld;

// 커스텀 월드 생성
var worldDef = new PhysicsWorldDefinition
{
    simulationMode = SimulationMode2D.Script,  // 수동 시뮬레이션
    gravity = new Vector2(0f, -9.81f),
    transformPlane = PhysicsWorld.TransformPlane.XY,  // XY, XZ, ZY
    drawThickness = 2f
};
var customWorld = PhysicsWorld.Create(worldDef);
```

### 시뮬레이션 모드

- **SimulationMode2D.FixedUpdate**: 자동, FixedUpdate 주기로 실행
- **SimulationMode2D.Update**: 자동, Update 주기로 실행
- **SimulationMode2D.Script**: 수동, `world.Simulate(deltaTime)` 호출 필요

```csharp
// Script 모드에서 수동 시뮬레이션
world.Simulate(1f / 60f);
```

### 수명 관리

- 기본 월드: Editor 시작 시 생성, Play Mode 전환 시 재생성. Player 빌드에서는 앱 시작/종료와 동일
- 커스텀 월드: 스크립트에서 명시적 Create/Destroy 필요
- Editor Play Mode 전환 시 커스텀 월드 자동 파괴
- 월드 간 객체는 상호작용 불가 (완전 격리)

### Transform Plane

```csharp
// XZ 평면으로 3D 톱다운 뷰 사용
var def = new PhysicsWorldDefinition { transformPlane = PhysicsWorld.TransformPlane.XZ };
```

- `TransformPlane.XY`: 기본, 2D 사이드 뷰
- `TransformPlane.XZ`: 3D 톱다운 뷰
- `TransformPlane.ZY`: 3D 사이드 뷰 (Z축 기준)

### Transform Write Mode (월드 레벨)

월드에서 Transform 쓰기를 활성화해야 개별 바디의 쓰기가 동작:

```csharp
// PhysicsWorldDefinition 또는 PhysicsLowLevelSettings(6000.5+: PhysicsCoreSettings2D)에서 설정
// 월드 레벨 모드: Off, Fast2D, Slow3D
// Off 이면 모든 바디의 Transform 쓰기 비활성
```

- `Off`: Transform 쓰기 안 함
- `Fast2D`: 빠른 2D 전용 쓰기 (설정된 평면 축만 영향)
- `Slow3D`: 느린 3D 쓰기 (다른 축 보존)

### 성능 설정

```csharp
// 워커 스레드 수 설정 (0~63, 기본: 플랫폼에 따라 자동)
world.simulationWorkers = 4;
```

### 주요 프로퍼티

| 프로퍼티 | 타입 | 설명 |
|---------|------|------|
| `isValid` | bool | 유효한 핸들인지 확인 |
| `isDefaultWorld` | bool | 기본 월드 여부 |
| `gravity` | Vector2 | 중력 벡터 |
| `transformPlane` | TransformPlane | 2D 평면 (XY, XZ, ZY) |
| `drawOptions` | DrawOptions | 디버그 드로잉 플래그 |
| `drawFillOptions` | DrawFillOptions | 드로잉 채우기 설정 |
| `drawColors` | DrawColors | 드로잉 색상 설정 |
| `drawFillAlpha` | float | 드로잉 투명도 |
| `drawThickness` | float | 선/테두리 두께 |
| `autoContactCallbacks` | bool | 자동 접촉 콜백 |
| `autoTriggerCallbacks` | bool | 자동 트리거 콜백 |
| `autoBodyUpdateCallbacks` | bool | 자동 바디 업데이트 콜백 |
| `autoJointThresholdCallbacks` | bool | 자동 조인트 임계값 콜백 |
| `simulationWorkers` | int | 워커 스레드 수 (0~63) |

### 이벤트 ReadOnlySpan 접근

```csharp
// 시뮬레이션 후 이벤트 직접 읽기 (Dispose 불필요)
ReadOnlySpan<PhysicsEvents.ContactBeginEvent> contacts = world.contactBeginEvents;
ReadOnlySpan<PhysicsEvents.ContactEndEvent> contactEnds = world.contactEndEvents;
ReadOnlySpan<PhysicsEvents.TriggerBeginEvent> triggerBegins = world.triggerBeginEvents;
ReadOnlySpan<PhysicsEvents.TriggerEndEvent> triggerEnds = world.triggerEndEvents;
ReadOnlySpan<PhysicsEvents.ContactHitEvent> hits = world.contactHitEvents;
ReadOnlySpan<PhysicsEvents.BodyUpdateEvent> bodyUpdates = world.bodyUpdateEvents;
ReadOnlySpan<PhysicsEvents.JointThresholdEvent> thresholds = world.jointThresholdEvents;
```

---

## PhysicsBody 상세

### 바디 타입

| 타입 | 설명 | 용도 |
|------|------|------|
| `PhysicsBody.BodyType.Static` | 고정 위치, 이동 불가 | 벽, 바닥, 레벨 지오메트리 |
| `PhysicsBody.BodyType.Dynamic` | 힘/중력 영향, 모든 타입과 상호작용 | 플레이어, 아이템, 물리 오브젝트 |
| `PhysicsBody.BodyType.Kinematic` | 외부 힘 무시, 속도로만 이동 | 엘리베이터, 플랫폼, 이동 장애물 |

### 주요 프로퍼티

| 프로퍼티 | 타입 | 설명 |
|---------|------|------|
| `position` | Vector2 | 월드 공간 위치 |
| `rotation` | PhysicsRotate | 회전 |
| `linearVelocity` | Vector2 | 선형 속도 |
| `angularVelocity` | float | 각속도 (rad/s) |
| `mass` | float | 질량 (Shape density 기반 계산) |
| `centerOfMass` | Vector2 | 질량 중심 (로컬) |
| `linearDamping` | float | 선형 감쇠 |
| `angularDamping` | float | 각 감쇠 |
| `gravityScale` | float | 중력 배율 |
| `sleepingAllowed` | bool | 슬립 허용 여부 |
| `sleepingThreshold` | float | 슬립 진입 임계값 |
| `awake` | bool | 현재 깨어있는지 (설정으로 강제 깨우기 가능) |
| `fastCollisionsAllowed` | bool | CCD 활성화 (모든 바디 타입과 터널링 방지) |
| `fastRotationAllowed` | bool | 빠른 회전 허용 (원형 셰이프 전용) |
| `transformObject` | Transform | Unity Transform 동기화 대상 |
| `transformWriteMode` | TransformWriteMode | Transform 쓰기 방식 |
| `userData` | PhysicsUserData | 커스텀 데이터 |
| `callbackTarget` | Object | 콜백 대상 MonoBehaviour |

### Transform Write Mode

```csharp
var bodyDef = new PhysicsBodyDefinition
{
    transformWriteMode = PhysicsBody.TransformWriteMode.Current,
    position = (Vector2)transform.position
};
var body = world.CreateBody(bodyDef);
body.transformObject = transform;
```

모드:
- `Off`: Transform 쓰기 안 함
- `Current`: 현재 Transform에 직접 쓰기
- `Fast2D`: 빠른 2D 전용 쓰기 (다른 축 0으로 설정)
- `Slow3D`: 느린 3D 쓰기 (기존 3D 회전 유지)

### Origin vs Center of Mass

- **Origin**: PhysicsShape/PhysicsJoint가 부착되는 기준점 = `body.position`
- **Center of Mass**: 부착된 Shape의 density와 면적으로 자동 계산된 질량 중심
- 두 값은 일반적으로 다름 - position 변경은 origin만 변경

### 슬립 시스템

정지 상태의 바디는 자동으로 슬립에 진입하여 CPU 절약:
- 접촉 아일랜드 내 어느 바디가 깨어나면 전체 아일랜드 깨어남
- 슬립을 "이동 안 함"의 일반 지표로 사용하지 말 것

### CCD (Fast Collisions)

기본적으로 Dynamic-Static 간에만 CCD 적용. `fastCollisionsAllowed = true`로 모든 바디 타입과 CCD 활성화 (투사체 등에 필요).

### Fast Rotation

시뮬레이션 안정성을 위해 회전 속도가 제한됨. `fastRotationAllowed = true`로 원형 셰이프(바퀴, 공)의 빠른 회전을 허용. 접촉 터널링 없이 고속 회전 가능.

### Body Constraints

자유도 제거를 통한 움직임 제한:
- Position X/Y 잠금
- Rotation 잠금

### 배치 생성/파괴

```csharp
// 동일 Definition으로 여러 바디 생성
using var bodies = world.CreateBodyBatch(bodyDef, 50);

// 개별 Definition으로 여러 바디 생성
var defs = new NativeArray<PhysicsBodyDefinition>(count, Allocator.Temp);
for (var i = 0; i < count; ++i)
    defs[i] = new PhysicsBodyDefinition { type = PhysicsBody.BodyType.Dynamic, position = Vector2.right * i };
using var bodies = world.CreateBodyBatch(defs);
defs.Dispose();

// 배치 파괴
PhysicsWorld.DestroyBodyBatch(bodies);
```

### 정적 생성 메서드

```csharp
// world.CreateBody() 와 동일
var body = PhysicsBody.Create(world);
var body2 = PhysicsBody.Create(world, bodyDef);
```

---

## PhysicsShape 상세

### 지오메트리 타입

| 타입 | 설명 | 생성 예시 |
|------|------|---------|
| **CircleGeometry** | 원 | `new CircleGeometry { center = Vector2.zero, radius = 1f }` |
| **CapsuleGeometry** | 캡슐 | `new CapsuleGeometry { center1 = Vector2.down, center2 = Vector2.up, radius = 0.5f }` |
| **PolygonGeometry** | 다각형 | `PolygonGeometry.CreateBox(size: Vector2.one, radius: 0.25f)` |
| **SegmentGeometry** | 선분 | `new SegmentGeometry { point1 = Vector2.left, point2 = Vector2.right }` |
| **ChainSegmentGeometry** | 체인 세그먼트 | PhysicsChain에서 자동 생성 |

각 지오메트리에는 `defaultGeometry` 정적 프로퍼티 존재.

### 지오메트리 인스턴스 메서드 (공통)

모든 지오메트리 타입은 다음 메서드를 제공:

```csharp
// AABB 계산
var aabb = circleGeometry.CalculateAABB(physicsTransform);

// 레이캐스트
var rayResult = circleGeometry.CastRay(rayInput, physicsTransform);

// 셰이프 캐스트
var castResult = circleGeometry.CastShape(otherGeometry, otherTransform, myTransform);

// 최근접점
var closest = circleGeometry.ClosestPoint(point, physicsTransform);

// 포인트 오버랩 테스트
bool contains = circleGeometry.OverlapPoint(point, physicsTransform);

// 지오메트리 간 교차 검사
var intersection = circleGeometry.Intersect(capsuleGeometry, myTransform, otherTransform);

// 변환
var moved = circleGeometry.Transform(physicsTransform);
var local = circleGeometry.InverseTransform(physicsTransform);
```

### PhysicsShapeDefinition 상세

```csharp
var shapeDef = new PhysicsShapeDefinition
{
    // 접촉 필터
    contactFilter = new PhysicsShape.ContactFilter
    {
        categories = PhysicsMask.One,   // 이 셰이프가 속한 카테고리 (64비트)
        contacts = PhysicsMask.All      // 접촉 허용 카테고리 (64비트)
    },

    // 표면 재질
    surfaceMaterial = new PhysicsShape.SurfaceMaterial
    {
        bounciness = 0.8f,              // 탄성 (0~1)
        friction = 0.3f,                // 마찰
        rollingResistance = 0.1f,       // 구르기 저항
        tangentSpeed = 0f,              // 접선 속도 (컨베이어 벨트)
        customColor = Color.red         // 디버그 렌더링 색상
    },

    isTrigger = false,                  // 트리거 모드
    density = 1f                        // 밀도 (면적 * density = mass 기여)

    // Mover Data: CastMover 유틸리티의 캐릭터 컨트롤러 응답 설정
    // moverData = ...
};
```

### Chain (체인 세그먼트)

연속 선분으로 구성된 영역 경계:

```csharp
var points = new[] {
    new Vector2(-5f, 5f), new Vector2(5f, 5f),
    new Vector2(5f, -5f), new Vector2(-5f, -5f)
};
body.CreateChain(
    new ChainGeometry(points),
    new PhysicsChainDefinition { isLoop = true }  // 루프 여부
);
```

`PhysicsChainDefinition`에서 `surfaceMaterial` 설정 가능.

### 지오메트리 변환

모든 지오메트리는 `Transform`/`InverseTransform` 메서드 제공:

```csharp
var transform = new PhysicsTransform(new Vector2(2f, 3f));
var movedGeometry = CapsuleGeometry.defaultGeometry.Transform(transform);
```

### 지오메트리 읽기/쓰기

```csharp
// 셰이프 타입 확인
Debug.Log(shape.shapeType);  // PhysicsShape.ShapeType.Circle

// 지오메트리 읽기 (타입에 맞는 프로퍼티 사용)
var circle = shape.circleGeometry;

// 지오메트리 변경 (다른 타입으로도 변경 가능)
shape.circleGeometry = new CircleGeometry { radius = 2f };
```

### 이벤트 활성화

```csharp
shape.hitEvents = true;              // Contact Hit 이벤트
shape.contactEvents = true;          // Contact Begin/End 이벤트
shape.triggerEvents = true;          // Trigger Begin/End 이벤트
shape.contactFilterCallbacks = true; // 접촉 필터 콜백
shape.callbackTarget = this;         // 콜백 대상 MonoBehaviour
```

### Density와 Mass

```csharp
// 다중 Shape 추가 시 배치 질량 업데이트로 성능 향상
body.StartMassUpdate();  // 자동 질량 재계산 중지
body.CreateShape(circle1, shapeDef);
body.CreateShape(circle2, shapeDef);
body.ApplyMassFromShapes();  // 한번에 질량 재계산
```

### 배치 생성

```csharp
var geometries = new NativeArray<CircleGeometry>(count, Allocator.Temp);
for (var i = 0; i < count; ++i)
    geometries[i] = new CircleGeometry { center = Vector2.right * i, radius = (i + 1) * 0.1f };

using var shapes = body.CreateShapeBatch(geometries, shapeDef);
geometries.Dispose();

// 배치 파괴
PhysicsShape.DestroyBatch(shapes, updateMass: false);
```

---

## PhysicsJoint 상세

### 공통 프로퍼티

모든 조인트 타입에 공통:
- `bodyA`, `bodyB`: 연결된 두 바디
- `localAnchorA`, `localAnchorB`: 각 바디 로컬 공간의 앵커 포인트
- `collideConnected`: 연결된 바디 간 충돌 허용 여부
- `forceThreshold`, `torqueThreshold`: 조인트 힘/토크 임계값 (초과 시 JointThresholdEvent)
- `tuningFrequency`, `tuningDamping`: 조인트 튜닝 파라미터
- `currentConstraintForce`, `currentConstraintTorque`: 현재 제약 힘/토크 (읽기 전용)

### 조인트 타입별 특징

#### PhysicsDistanceJoint
두 바디를 일정 거리로 유지. 스프링, 모터, 선형 제한 지원. PhysicsHingeJoint의 선형 대응.

```csharp
var def = new PhysicsDistanceJointDefinition
{
    bodyA = body1, bodyB = body2,
    distance = 3f
};
world.CreateJoint(def);
```

#### PhysicsFixedJoint
두 바디를 완전 고정(용접). 상대 위치/회전 잠금. frequency/damping으로 강도 제어.

#### PhysicsHingeJoint
공유 지점을 중심으로 회전. 스프링, 모터, 각도 제한 지원. (Revolute Joint)

#### PhysicsIgnoreJoint
연결된 바디의 Shape 간 충돌/트리거 무시. (Filter Joint)

#### PhysicsRelativeJoint
상대 선형/각 속도를 스프링/모터로 제어. 드래그, 톱다운 마찰에 적합. (Motor Joint)

#### PhysicsSliderJoint
단일 상대 축을 따른 제약 이동. 스프링, 모터, 선형 제한 지원. (Prismatic Joint)

#### PhysicsWheelJoint
축 제약 이동 + 스프링/모터. 차량 바퀴에 적합.

### 정적 생성 메서드

```csharp
// 조인트도 정적 Create 메서드 지원
var joint = PhysicsDistanceJoint.Create(world, distanceJointDef);
```

---

## PhysicsQuery 상세

모든 쿼리는 읽기 전용, 스레드 안전. NativeArray 결과는 반드시 Dispose.

### Overlap 쿼리

```csharp
// AABB 오버랩
using var shapes = world.OverlapAABB(
    new PhysicsAABB { lowerBound = min, upperBound = max },
    PhysicsQuery.QueryFilter.Everything);

// 포인트 오버랩
using var shapes = world.OverlapPoint(point, filter);

// 지오메트리 오버랩
using var shapes = world.OverlapGeometry(circleGeometry, filter);

// Shape 오버랩
using var shapes = world.OverlapShape(existingShape, filter);

// ShapeProxy 오버랩
using var shapes = world.OverlapShapeProxy(shapeProxy, filter);

// Test 변형 (bool 반환, NativeArray 미할당)
bool hit = world.TestOverlapPoint(point, filter);
bool hit2 = world.TestOverlapAABB(aabb, filter);
```

### Cast 쿼리

모든 Cast 쿼리는 `NativeArray<PhysicsQuery.WorldCastResult>`를 반환한다. (`WorldCastRayResult`는 존재하지 않음)

`WorldCastResult` 프로퍼티: `shape`(PhysicsShape), `point`(Vector2), `normal`(Vector2), `fraction`(float)
유효성 확인: `result.shape.isValid`

```csharp
// 레이캐스트 - 반환: NativeArray<PhysicsQuery.WorldCastResult>
using var hits = world.CastRay(
    new PhysicsQuery.CastRayInput { origin = Vector2.zero, translation = Vector2.up * 10f },
    PhysicsQuery.QueryFilter.Everything);

if (hits.Length > 0)
{
    PhysicsQuery.WorldCastResult hit = hits[0];
    Debug.Log($"Point: {hit.point}, Fraction: {hit.fraction}");
}

// 지오메트리 캐스트
using var swept = world.CastGeometry(
    geometry, castTranslation,
    PhysicsQuery.QueryFilter.Everything);

// Shape 캐스트
using var swept = world.CastShape(existingShape, castTranslation, filter);

// ShapeProxy 캐스트
using var swept = world.CastShapeProxy(shapeProxy, castTranslation, filter);

// Mover (캐릭터 컨트롤러 - 충돌 감지 + 해결)
var moverResult = world.CastMover(moverInput);

// ShapeProxy - 기존 Shape을 쿼리 입력으로 재사용 (별도 Geometry 불필요)
using var proxyOverlap = world.OverlapShapeProxy(shapeProxy, filter);
using var proxyCast = world.CastShapeProxy(shapeProxy, castTranslation, filter);

// TestOverlap 변형 (bool 반환, NativeArray 미할당 - 존재 여부만 확인 시 사용)
bool hasOverlap = world.TestOverlapPoint(point, filter);
bool hasAABBOverlap = world.TestOverlapAABB(aabb, filter);
bool hasGeomOverlap = world.TestOverlapGeometry(geometry, filter);
bool hasShapeOverlap = world.TestOverlapShape(existingShape, filter);
bool hasProxyOverlap = world.TestOverlapShapeProxy(shapeProxy, filter);
```

### QueryFilter

`PhysicsQuery.QueryFilter`와 `PhysicsShape.ContactFilter`는 다른 타입이다. 필드명이 다르므로 주의:

| 타입 | 소속 카테고리 | 대상 카테고리 |
|------|---|---|
| `PhysicsShape.ContactFilter` | `categories` | `contacts` |
| `PhysicsQuery.QueryFilter` | `categories` | **`hitCategories`** |

```csharp
// 기본 필터 (모든 것 포함)
var everything = PhysicsQuery.QueryFilter.Everything;

// 커스텀 QueryFilter - hitCategories 사용 (contacts 아님!)
var filter = new PhysicsQuery.QueryFilter
{
    categories = PhysicsMask.One,
    hitCategories = PhysicsMask.All
};

// PhysicsShape.ContactFilter - contacts 사용 (hitCategories 아님!)
var contactFilter = new PhysicsShape.ContactFilter
{
    categories = PhysicsMask.One,
    contacts = PhysicsMask.All
};
```

### 기하학 간 직접 교차 검사

```csharp
// PhysicsQuery의 정적 메서드
var result = PhysicsQuery.CapsuleAndCircle(capsuleGeometry, capsuleTransform, circleGeometry, circleTransform);

// 또는 지오메트리의 Intersect 오버로드
var result = capsuleGeometry.Intersect(circleGeometry, capsuleTransform, circleTransform);
```

### Job에서 쿼리 사용

```csharp
[BurstCompile]
struct RaycastJob : IJobParallelFor
{
    [ReadOnly] public PhysicsWorld World;
    [ReadOnly] public NativeArray<PhysicsQuery.CastRayInput> RayInputs;
    public NativeArray<Vector2> HitPoints;

    public void Execute(int index)
    {
        using var results = World.CastRay(RayInputs[index], PhysicsQuery.QueryFilter.Everything);
        HitPoints[index] = results.Length > 0 ? results[0].point : Vector2.zero;
    }
}
```

---

## 이벤트 시스템 상세

### 이벤트 종류

| 이벤트 | 설명 | Shape 활성화 프로퍼티 |
|--------|------|---------------------|
| Contact Hit | 속도 임계값 초과 충돌 | `hitEvents` |
| Contact Begin | 접촉 시작 | `contactEvents` |
| Contact End | 접촉 종료 | `contactEvents` |
| Trigger Begin | 트리거 오버랩 시작 | `triggerEvents` (양쪽 Shape 모두 활성화 필요) |
| Trigger End | 트리거 오버랩 종료 | `triggerEvents` |
| Body Update | 바디 시뮬레이션 업데이트 | N/A |
| Joint Threshold | 조인트 힘/토크 임계값 초과 | N/A |

### 콜백 인터페이스

```csharp
public class CollisionHandler : MonoBehaviour,
    PhysicsCallbacks.IContactCallback,
    PhysicsCallbacks.ITriggerCallback
{
    // IContactCallback
    public void OnContactBegin2D(PhysicsEvents.ContactBeginEvent beginEvent)
    {
        var contact = beginEvent.contactId.contact;
        foreach (var manifoldPoint in contact.manifold)
            Debug.Log($"Contact point: {manifoldPoint.point}");
    }

    public void OnContactEnd2D(PhysicsEvents.ContactEndEvent endEvent) { }

    // ITriggerCallback
    public void OnTriggerBegin2D(PhysicsEvents.TriggerBeginEvent beginEvent)
    {
        var visitorShape = beginEvent.visitorShape;
    }

    public void OnTriggerEnd2D(PhysicsEvents.TriggerEndEvent endEvent)
    {
        var visitorShape = endEvent.visitorShape;
    }
}
```

### IContactFilterCallback

충돌 쌍 커스텀 필터링 (메인 스레드 외에서도 호출 가능 - 스레드 안전 필수):

```csharp
public class CustomFilter : MonoBehaviour, PhysicsCallbacks.IContactFilterCallback
{
    // 메인 스레드 외에서 호출될 수 있음! 읽기 전용 작업만 수행
    // true = 충돌 허용, false = 무시
    public bool OnContactFilter2D(PhysicsEvents.ContactFilterEvent contactFilterEvent)
    {
        // shapeType 등 읽기 전용 프로퍼티만 사용
        var circlesContacting =
            contactFilterEvent.shapeA.shapeType == PhysicsShape.ShapeType.Circle &&
            contactFilterEvent.shapeB.shapeType == PhysicsShape.ShapeType.Circle;
        return !circlesContacting;  // 원-원 충돌 무시
    }
}

// 설정
shape.contactFilterCallbacks = true;
shape.callbackTarget = customFilter;
```

### 콜백 활성화

```csharp
// 자동 콜백 (시뮬레이션 후 자동 디스패치)
world.autoContactCallbacks = true;
world.autoTriggerCallbacks = true;
world.autoBodyUpdateCallbacks = true;
world.autoJointThresholdCallbacks = true;

// 수동 콜백 (직접 호출)
world.sendAllCallbacks();
world.sendContactCallbacks();
world.sendTriggerCallbacks();
world.sendBodyUpdateCallbacks();
world.sendJointThresholdCallbacks();
```

자동 + 수동 동시 사용 금지 (중복 콜백 발생).

---

## PhysicsComposer 상세

Boolean 연산으로 복합 지오메트리 합성:

```csharp
// PhysicsComposer.Create()로 생성 (new 사용하지 않음)
var composer = PhysicsComposer.Create(Allocator.Temp);

var circleGeometry = new CircleGeometry { radius = 2f };
var capsuleGeometry = new CapsuleGeometry { center1 = Vector2.down, center2 = Vector2.up, radius = 0.5f };

// 레이어 추가 (Operation: OR, AND, NOT, XOR)
composer.AddLayer(circleGeometry, PhysicsTransform.identity, PhysicsComposer.Operation.OR);
composer.AddLayer(capsuleGeometry, PhysicsTransform.identity, PhysicsComposer.Operation.XOR);

// 폴리곤 지오메트리 생성
using var outputGeometry = composer.CreatePolygonGeometry(vertexScale: Vector2.one, Allocator.Temp);

// 또는 체인 아웃라인 생성
// using var chainGeometry = composer.CreateChainGeometry(vertexScale: Vector2.one, Allocator.Temp);

// Composer 파괴
composer.Destroy();

// 생성된 지오메트리로 Shape 생성
using var shapes = body.CreateShapeBatch(outputGeometry, PhysicsShapeDefinition.defaultDefinition);
```

지원 레이어 지오메트리: CircleGeometry, CapsuleGeometry, PolygonGeometry, PhysicsShape, Vector2[] 점

---

## PhysicsDestructor 상세

### Slice (자르기)

레이를 따라 지오메트리를 좌/우로 분할:

```csharp
// 입력 지오메트리 준비 (PolygonGeometry 배열)
using var polygonGeometries = PolygonGeometry.CreatePolygons(outlineVertices, PhysicsTransform.identity, Vector2.one);

var targetGeometry = new PhysicsDestructor.FragmentGeometry(PhysicsTransform.identity, polygonGeometries);

// 레이 정의 (원점 + 방향/거리)
var rayOrigin = Vector2.zero;
var rayTranslation = new Vector2(20f, 10f);

// 슬라이스 실행
var sliceResult = PhysicsDestructor.Slice(targetGeometry, rayOrigin, rayTranslation, Allocator.Temp);

// 결과 사용
if (sliceResult.leftGeometry.IsCreated)
{
    var leftBody = world.CreateBody();
    using var shapes = leftBody.CreateShapeBatch(sliceResult.leftGeometry, PhysicsShapeDefinition.defaultDefinition);
}
if (sliceResult.rightGeometry.IsCreated)
{
    var rightBody = world.CreateBody();
    using var shapes = rightBody.CreateShapeBatch(sliceResult.rightGeometry, PhysicsShapeDefinition.defaultDefinition);
}

sliceResult.Dispose();
```

### Fragment (파편화)

포인트 기반으로 지오메트리를 파편으로 분해:

```csharp
using var polygonGeometries = PolygonGeometry.CreatePolygons(outlineVertices, PhysicsTransform.identity, Vector2.one);
var targetGeometry = new PhysicsDestructor.FragmentGeometry(PhysicsTransform.identity, polygonGeometries);

// 파편화 실행
var fragmentResult = PhysicsDestructor.Fragment(targetGeometry, fragmentPoints, Allocator.Temp);

// unbroken = 파편 포인트에 겹치지 않은 지오메트리
if (fragmentResult.unbrokenGeometry.IsCreated)
{
    var unbrokenBody = world.CreateBody();
    using var shapes = unbrokenBody.CreateShapeBatch(fragmentResult.unbrokenGeometry, PhysicsShapeDefinition.defaultDefinition);
}

// broken = 파편 포인트에 겹친 지오메트리
if (fragmentResult.brokenGeometry.IsCreated)
{
    var brokenBody = world.CreateBody();
    using var shapes = brokenBody.CreateShapeBatch(fragmentResult.brokenGeometry, PhysicsShapeDefinition.defaultDefinition);
}

fragmentResult.Dispose();
```

마스크 지오메트리를 사용한 카빙 후 파편화도 가능.

---

## PhysicsLayers 상세

### 전역 레이어 vs 물리 레이어

- 전역 레이어: 32비트, Unity 기본 LayerMask와 공유
- 물리 레이어: 64비트, PhysicsMask 전용, PhysicsLowLevelSettings2D에서 "Use Full Layers" 활성화 필요

### 레이어 변환

```csharp
PhysicsMask mask = PhysicsLayers.GetLayerMask("Player", "Enemy");
string name = PhysicsLayers.GetLayerName(5);
int ordinal = PhysicsLayers.GetLayerOrdinal("Player");
```

시스템 전환은 안전 - 기존 PhysicsMask 값 유지, 이름 매핑만 변경.

### 레이어를 마스크가 아닌 원시 비트로 표시

```csharp
[PhysicsMask.ShowAsPhysicsMask]
public PhysicsMask myCustomFlags;  // Inspector에서 64비트 원시 마스크로 표시
```

---

## PhysicsTransform 상세

```csharp
// 생성
var t1 = PhysicsTransform.identity;
var t2 = new PhysicsTransform(new Vector2(10f, 20f));
var t3 = new PhysicsTransform(new Vector2(10f, 20f), new PhysicsRotate(PhysicsMath.ToRadians(45f)));

// 연산
var combined = t1.MultiplyTransform(t2);
var inverse = t1.InverseMultiplyTransform(t2);
var point = t1.TransformPoint(Vector2.one);
var localPoint = t1.InverseTransformPoint(worldPoint);
```

---

## PhysicsMath 상세

### TransformPlane 변환

```csharp
var transformPlane = world.transformPlane;

// 3D -> 2D
var pos2D = PhysicsMath.ToPosition2D(transform.position, transformPlane);
var rot2D = PhysicsMath.ToRotation2D(transform.rotation, transformPlane);

// 2D -> 3D (기존 3D 값을 참조로 전달하여 누락 축 보존)
transform.position = PhysicsMath.ToPosition3D(pos2D, transform.position, transformPlane);
transform.rotation = PhysicsMath.ToRotationSlow3D(rot2D, transform.rotation, transformPlane);
// 또는 빠른 버전 (누락 축을 0으로)
transform.rotation = PhysicsMath.ToRotationFast3D(rot2D, transformPlane);
```

### 유틸리티

```csharp
PhysicsMath.ToRadians(degrees);
PhysicsMath.ToDegrees(radians);
PhysicsMath.MaxAbsComponent(vector);
PhysicsMath.MinAbsComponent(vector);
PhysicsMath.Swizzle(vector, transformPlane);
PhysicsMath.ToPhysicsTransform(unityTransform, transformPlane);
```

### 결정론적 수학

```csharp
PhysicsMath.PI;
PhysicsMath.TAU;
PhysicsMath.Atan2(y, x);  // 결정론적 atan2
PhysicsMath.CosSin(angle);  // 결정론적 cos/sin
PhysicsMath.SpringDamper(frequency, damping);
```

---

## 디버그 드로잉 상세

### 드로잉 옵션 (월드 설정)

```csharp
world.drawOptions = PhysicsWorld.DrawOptions.Bodies | PhysicsWorld.DrawOptions.Shapes;
world.drawThickness = 2f;
world.drawFillAlpha = 0.3f;
```

### 기본 프리미티브 드로잉

```csharp
world.DrawLine(start, end, Color.cornflowerBlue);
world.DrawCircle(center, radius, Color.forestGreen);
world.DrawPoint(position, pixelRadius, Color.gold);
world.DrawBox(physicsTransform, size, Color.cyan);
world.DrawCapsule(center1, center2, radius, Color.orchid);
world.DrawLineStrip(points, Color.red);
world.DrawTransformAxis(physicsTransform, Color.white);
```

### 지오메트리 드로잉

```csharp
var circleGeometry = new CircleGeometry { radius = 3f };
var capsuleGeometry = new CapsuleGeometry { center1 = Vector2.down, center2 = Vector2.up, radius = 2f };
var polygonGeometry = PolygonGeometry.CreateBox(size: new Vector2(3f, 4f), radius: 0.5f);

var transform = new PhysicsTransform { position = new Vector2(5f, 6f) };

world.DrawGeometry(circleGeometry, transform, Color.cornflowerBlue);
world.DrawGeometry(capsuleGeometry, transform, Color.forestGreen);
world.DrawGeometry(polygonGeometry, transform, Color.orchid);
```

### 지속 시간

```csharp
// 기본: 1프레임
world.DrawCircle(center, radius, Color.red);

// 5초간 지속
world.DrawCircle(center, radius, Color.red, lifetime: 5f);

// 사용자 제출 드로우 초기화
world.ClearDraw();
```

---

## Component Authoring (소유권)

### 소유권 설정

```csharp
class GearComponent : MonoBehaviour
{
    PhysicsBody _body;
    int _ownerKey;

    void OnEnable()
    {
        _body = PhysicsWorld.defaultWorld.CreateBody();
        _ownerKey = _body.SetOwner(this);  // 소유자 설정, ownerKey 반환
        // 소유권 설정 후 변경 불가
    }

    void OnDisable()
    {
        _body.Destroy(_ownerKey);  // ownerKey 필수
    }
}
```

소유권 없이 Destroy 호출 시:
`Cannot destroy a body that is owned without a valid owner key being specified.`

소유권은 방어적 메커니즘 - 암호화 수준 보안이 아닌 실수 방지용.
기본 PhysicsWorld는 Unity가 소유하므로 사용자 코드에서 Destroy 불가.

---

## PhysicsAABB 상세

2D 축 정렬 경계 상자. 공간 쿼리, 월드 쿼리, 시각화에 활용.

```csharp
var aabb = new PhysicsAABB
{
    lowerBound = new Vector2(-3f, -2f),
    upperBound = new Vector2(4f, 6f)
};
```

### 프로퍼티

| 프로퍼티 | 타입 | 설명 |
|---------|------|------|
| `lowerBound` | Vector2 | 하한 좌표 |
| `upperBound` | Vector2 | 상한 좌표 |
| `center` | Vector2 | 중심점 (읽기 전용) |
| `extents` | Vector2 | 반 크기 (읽기 전용) |
| `perimeter` | float | 둘레 (읽기 전용) |
| `isValid` | bool | 유효한 경계인지 확인 |

### 메서드

```csharp
// 포함 관계 검사
bool contains = aabb.Contains(otherAABB);

// AABB 간 겹침 검사
bool overlaps = aabb.Overlap(otherAABB);

// 포인트 포함 검사
bool pointInside = aabb.OverlapPoint(point);

// 레이캐스트
var rayResult = aabb.CastRay(rayInput);

// 잘못된 바운드 정규화 (lower > upper인 경우 수정)
var normalized = aabb.Normalized();
```

---

## PhysicsMask 상세

64비트 물리 전용 레이어 마스크.

### 생성

```csharp
// 정적 상수
var all = PhysicsMask.All;     // 모든 비트 설정
var none = PhysicsMask.None;   // 모든 비트 해제
var one = PhysicsMask.One;     // 비트 0만 설정

// 특정 비트 인덱스로 생성
var mask = new PhysicsMask(1, 4, 10, 60);

// 기본 생성자 (모든 비트 해제)
var empty = new PhysicsMask();

// 레거시 LayerMask에서 변환
PhysicsMask fromLegacy = legacyLayerMask;
```

### 비트 조작

```csharp
mask.SetBit(5);          // 비트 5 설정
mask.ResetBit(5);        // 비트 5 해제
bool isSet = mask.IsBitSet(5);           // 비트 5 확인
bool allSet = mask.AreBitsSet(otherMask); // 다중 비트 확인

// 하위 64비트 직접 접근
long raw = mask.bitMask;

// 레거시 LayerMask로 변환 (하위 32비트)
LayerMask legacy = mask.ToLayerMask();
```

### 비트 연산

```csharp
var combined = maskA | maskB;   // OR
var filtered = maskA & maskB;   // AND
var inverted = ~mask;           // NOT
var toggled = maskA ^ maskB;    // XOR
var shifted = mask << 3;        // Left Shift
var rShifted = mask >> 2;       // Right Shift
```

### 이터레이션

```csharp
// 설정된 모든 비트 인덱스 순회
foreach (var bitIndex in mask)
{
    Debug.Log($"Bit {bitIndex} is set");
}
```

### Inspector 표시

```csharp
// 기본: 물리 레이어 이름으로 표시
public PhysicsMask layerMask;

// 원시 64비트 마스크로 표시
[PhysicsMask.ShowAsPhysicsMask]
public PhysicsMask rawFlags;
```
