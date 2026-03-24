# PhysicsCore 2D (LowLevel Physics 2D) - 실전 코드 예제

모든 예제는 Unity 공식 PhysicsExamples2D Primer 프로젝트 기반.

## 기본 설정: 월드에 동적 바디 생성

```csharp
using UnityEngine;
#if UNITY_6000_5_OR_NEWER
using Unity.U2D.Physics;
#else
using UnityEngine.LowLevelPhysics2D;
#endif

public class BasicPhysicsSetup : MonoBehaviour
{
    public PhysicsBodyDefinition BodyDefinition = PhysicsBodyDefinition.defaultDefinition;
    public PhysicsShapeDefinition ShapeDefinition = PhysicsShapeDefinition.defaultDefinition;
    public CircleGeometry CircleGeometry = CircleGeometry.defaultGeometry;

    private PhysicsBody _body;

    private void OnEnable()
    {
        var world = PhysicsWorld.defaultWorld;
        _body = world.CreateBody(BodyDefinition);

        // Shape 생성 (Body에 부착)
        _body.CreateShape(CircleGeometry, ShapeDefinition);
    }

    private void OnDisable()
    {
        _body.Destroy();
    }
}
```

## 기본 월드 사용

```csharp
public class UseDefaultPhysicsWorld : MonoBehaviour
{
    private PhysicsWorld _world;

    private void Start()
    {
        _world = PhysicsWorld.defaultWorld;
        Debug.Log(_world);  // 월드 ID 출력
    }
}
```

## 커스텀 월드 생성/파괴

```csharp
public class CreatePhysicsWorld : MonoBehaviour
{
    public PhysicsWorldDefinition WorldDefinition = PhysicsWorldDefinition.defaultDefinition;

    private void Start()
    {
        // 기본 Definition으로 생성
        var world1 = PhysicsWorld.Create();
        Debug.Log(world1);
        world1.Destroy();

        // 커스텀 Definition으로 생성
        var world2 = PhysicsWorld.Create(WorldDefinition);
        Debug.Log(world2);
        world2.Destroy();

        // 중력 반전 월드
        var myDef = PhysicsWorldDefinition.defaultDefinition;
        myDef.gravity = Vector2.up * 10f;
        var world3 = PhysicsWorld.Create(myDef);
        world3.Destroy();
    }
}
```

## Definition 재사용으로 대량 생성

```csharp
public class ReuseDefinitions : MonoBehaviour
{
    public PhysicsBodyDefinition BodyDefinition = PhysicsBodyDefinition.defaultDefinition;
    public PhysicsShapeDefinition ShapeDefinition = PhysicsShapeDefinition.defaultDefinition;
    public CircleGeometry MyCircleGeometry = CircleGeometry.defaultGeometry;

    private PhysicsWorld _world;

    private void OnEnable()
    {
        _world = PhysicsWorld.Create();

        for (var n = 0; n < 10; n++)
        {
            BodyDefinition.position = new Vector2(-4.5f + n, 0f);
            var body = _world.CreateBody(BodyDefinition);

            MyCircleGeometry.radius = n * 0.2f + 0.2f;
            body.CreateShape(MyCircleGeometry, ShapeDefinition);
        }
    }

    private void OnDisable()
    {
        _world.Destroy();  // 월드 파괴 시 모든 내용물 자동 파괴
    }
}
```

## 모든 Shape 타입

```csharp
public class PhysicsShapeTypes : MonoBehaviour
{
    private PhysicsWorld _world;

    private void OnEnable()
    {
        _world = PhysicsWorld.Create();

        // Circle
        var body1 = _world.CreateBody(new PhysicsBodyDefinition { position = new Vector2(-4f, 0f) });
        body1.CreateShape(
            CircleGeometry.defaultGeometry,
            new PhysicsShapeDefinition { surfaceMaterial = new PhysicsShape.SurfaceMaterial { customColor = Color.red } }
        );

        // Capsule
        var body2 = _world.CreateBody(new PhysicsBodyDefinition { position = new Vector2(-2f, 0f) });
        body2.CreateShape(
            CapsuleGeometry.defaultGeometry,
            new PhysicsShapeDefinition { surfaceMaterial = new PhysicsShape.SurfaceMaterial { customColor = Color.green } }
        );

        // Polygon
        var body3 = _world.CreateBody();
        body3.CreateShape(
            PolygonGeometry.defaultGeometry,
            new PhysicsShapeDefinition { surfaceMaterial = new PhysicsShape.SurfaceMaterial { customColor = Color.blue } }
        );

        // Segment
        var body4 = _world.CreateBody(new PhysicsBodyDefinition { position = new Vector2(2f, 0f) });
        body4.CreateShape(
            SegmentGeometry.defaultGeometry,
            new PhysicsShapeDefinition { surfaceMaterial = new PhysicsShape.SurfaceMaterial { customColor = Color.yellow } }
        );

        // Chain (연속 선분)
        var body5 = _world.CreateBody(new PhysicsBodyDefinition { position = new Vector2(4f, 0f) });
        var points = new[] {
            new Vector2(-1f, -0.5f), new Vector2(-0.5f, 1f),
            new Vector2(0f, 1f), new Vector2(0.5f, 0.5f), new Vector2(1f, -0.5f)
        };
        body5.CreateChain(
            new ChainGeometry(points),
            new PhysicsChainDefinition {
                surfaceMaterial = new PhysicsShape.SurfaceMaterial { customColor = Color.magenta },
                isLoop = true
            }
        );
    }

    private void OnDisable()
    {
        _world.Destroy();
    }
}
```

## 지면/벽 만들기 (Chain + Static Body)

```csharp
using Unity.Collections;

public class CreateGroundArea : MonoBehaviour
{
    private PhysicsWorld _world;

    private void OnEnable()
    {
        _world = PhysicsWorld.Create();

        var groundBody = _world.CreateBody();  // 기본 = Static

        var extents = new Vector2(8f, 5f);
        using var points = new NativeList<Vector2>(Allocator.Temp)
        {
            new(-extents.x, extents.y),
            new(extents.x, extents.y),
            new(extents.x, -extents.y),
            new(-extents.x, -extents.y)
        };

        groundBody.CreateChain(
            new ChainGeometry(points.AsArray()),
            PhysicsChainDefinition.defaultDefinition
        );
    }

    private void OnDisable()
    {
        _world.Destroy();
    }
}
```

## 충돌 + 탄성/마찰

```csharp
using Unity.Collections;

public class PhysicsShapeContact : MonoBehaviour
{
    private PhysicsWorld _world;

    private void OnEnable()
    {
        _world = PhysicsWorld.Create();
        CreateArea();

        var shapeDef = new PhysicsShapeDefinition
        {
            contactFilter = new PhysicsShape.ContactFilter {
                categories = PhysicsMask.One,
                contacts = PhysicsMask.All
            },
            surfaceMaterial = new PhysicsShape.SurfaceMaterial {
                bounciness = 0.8f,
                friction = 0.3f,
                rollingResistance = 0.1f
            }
        };

        var body1 = _world.CreateBody(new PhysicsBodyDefinition {
            type = PhysicsBody.BodyType.Dynamic,
            position = new Vector2(-0.25f, 0f)
        });
        var body2 = _world.CreateBody(new PhysicsBodyDefinition {
            type = PhysicsBody.BodyType.Dynamic,
            position = new Vector2(0.25f, 4f)
        });

        body1.CreateShape(CircleGeometry.defaultGeometry, shapeDef);
        body2.CreateShape(CircleGeometry.defaultGeometry, shapeDef);
    }

    private void OnDisable() => _world.Destroy();

    private void CreateArea()
    {
        var groundBody = _world.CreateBody();
        var extents = new Vector2(8f, 5f);
        using var points = new NativeList<Vector2>(Allocator.Temp)
        {
            new(-extents.x, extents.y), new(extents.x, extents.y),
            new(extents.x, -extents.y), new(-extents.x, -extents.y)
        };
        groundBody.CreateChain(new ChainGeometry(points.AsArray()), PhysicsChainDefinition.defaultDefinition);
    }
}
```

## Contact 콜백

```csharp
public class PhysicsShapeContactCallback : MonoBehaviour, PhysicsCallbacks.IContactCallback
{
    private PhysicsWorld _world;

    private void OnEnable()
    {
        _world = PhysicsWorld.Create();
        CreateArea();

        var shapeDef = new PhysicsShapeDefinition
        {
            contactFilter = new PhysicsShape.ContactFilter {
                categories = PhysicsMask.One, contacts = PhysicsMask.All
            },
            surfaceMaterial = new PhysicsShape.SurfaceMaterial { bounciness = 0.9f }
        };

        var body1 = _world.CreateBody(new PhysicsBodyDefinition {
            type = PhysicsBody.BodyType.Dynamic, position = new Vector2(-0.25f, 2f)
        });
        var body2 = _world.CreateBody(new PhysicsBodyDefinition {
            type = PhysicsBody.BodyType.Dynamic, position = new Vector2(0.25f, 4f)
        });

        var shape1 = body1.CreateShape(CircleGeometry.defaultGeometry, shapeDef);
        var shape2 = body2.CreateShape(CircleGeometry.defaultGeometry, shapeDef);

        // 이벤트 활성화 + 콜백 타겟 설정
        shape1.contactEvents = true;
        shape2.contactEvents = true;
        shape1.callbackTarget = shape2.callbackTarget = this;
    }

    public void OnContactBegin2D(PhysicsEvents.ContactBeginEvent beginEvent)
    {
        var contact = beginEvent.contactId.contact;
        foreach (var manifoldPoint in contact.manifold)
            _world.DrawPoint(manifoldPoint.point, 25f, Color.yellow, lifetime: 10f);
    }

    public void OnContactEnd2D(PhysicsEvents.ContactEndEvent endEvent) { }

    private void OnDisable() => _world.Destroy();
    private void CreateArea() { /* ... 위와 동일 ... */ }
}
```

## Trigger 콜백

```csharp
public class PhysicsShapeTriggerCallback : MonoBehaviour, PhysicsCallbacks.ITriggerCallback
{
    private PhysicsWorld _world;

    private void OnEnable()
    {
        _world = PhysicsWorld.Create();
        CreateArea();

        var shapeDef = new PhysicsShapeDefinition
        {
            contactFilter = new PhysicsShape.ContactFilter {
                categories = PhysicsMask.One, contacts = PhysicsMask.All
            },
            surfaceMaterial = new PhysicsShape.SurfaceMaterial { bounciness = 0.9f }
        };

        // 비트리거 바디 (방문자)
        var visitorBody = _world.CreateBody(new PhysicsBodyDefinition {
            type = PhysicsBody.BodyType.Dynamic, position = new Vector2(0f, 4f)
        });
        var visitorShape = visitorBody.CreateShape(CircleGeometry.defaultGeometry, shapeDef);

        // 트리거 바디
        var triggerBody = _world.CreateBody(new PhysicsBodyDefinition {
            type = PhysicsBody.BodyType.Static, position = new Vector2(0f, -4f)
        });
        shapeDef.isTrigger = true;
        var triggerShape = triggerBody.CreateShape(CircleGeometry.defaultGeometry, shapeDef);

        // 트리거 이벤트는 양쪽 Shape 모두 활성화 필요
        visitorShape.triggerEvents = true;
        triggerShape.triggerEvents = true;
        visitorShape.callbackTarget = triggerShape.callbackTarget = this;
    }

    public void OnTriggerBegin2D(PhysicsEvents.TriggerBeginEvent beginEvent)
    {
        var visitorShape = beginEvent.visitorShape;
        var sm = visitorShape.surfaceMaterial;
        sm.customColor = Color.magenta;
        visitorShape.surfaceMaterial = sm;
    }

    public void OnTriggerEnd2D(PhysicsEvents.TriggerEndEvent endEvent)
    {
        var visitorShape = endEvent.visitorShape;
        var sm = visitorShape.surfaceMaterial;
        sm.customColor = Color.clear;  // 기본 색상 복원
        visitorShape.surfaceMaterial = sm;
    }

    private void OnDisable() => _world.Destroy();
    private void CreateArea() { /* ... */ }
}
```

## Contact Filter 콜백 (커스텀 충돌 필터)

```csharp
public class PhysicsShapeContactFiltering : MonoBehaviour, PhysicsCallbacks.IContactFilterCallback
{
    private PhysicsWorld _world;

    private void OnEnable()
    {
        _world = PhysicsWorld.Create();
        CreateArea();

        var shapeDef = new PhysicsShapeDefinition
        {
            contactFilter = new PhysicsShape.ContactFilter {
                categories = PhysicsMask.One, contacts = PhysicsMask.All
            },
            surfaceMaterial = new PhysicsShape.SurfaceMaterial {
                bounciness = 0.8f, friction = 0.3f, rollingResistance = 0.1f
            }
        };

        var body1 = _world.CreateBody(new PhysicsBodyDefinition {
            type = PhysicsBody.BodyType.Dynamic, position = new Vector2(-0.25f, 0f)
        });
        var body2 = _world.CreateBody(new PhysicsBodyDefinition {
            type = PhysicsBody.BodyType.Dynamic, position = new Vector2(0.25f, 4f)
        });

        var shape1 = body1.CreateShape(CircleGeometry.defaultGeometry, shapeDef);
        var shape2 = body2.CreateShape(CircleGeometry.defaultGeometry, shapeDef);

        shape1.contactFilterCallbacks = true;
        shape2.contactFilterCallbacks = true;
        shape1.callbackTarget = shape2.callbackTarget = this;
    }

    // 메인 스레드 외에서 호출될 수 있음 - 스레드 안전 필수!
    // 쓰기 작업 금지, 읽기 전용 프로퍼티만 사용
    public bool OnContactFilter2D(PhysicsEvents.ContactFilterEvent contactFilterEvent)
    {
        var circlesContacting =
            contactFilterEvent.shapeA.shapeType == PhysicsShape.ShapeType.Circle &&
            contactFilterEvent.shapeB.shapeType == PhysicsShape.ShapeType.Circle;
        return !circlesContacting;  // 원-원 충돌 무시, 지면과는 충돌 허용
    }

    private void OnDisable() => _world.Destroy();
    private void CreateArea() { /* ... */ }
}
```

## UserData 사용

```csharp
public class CreatePhysicsUserData : MonoBehaviour
{
    public PhysicsUserData UserData;

    private PhysicsBody _body;
    private PhysicsShape _shape;

    private void OnEnable()
    {
        var world = PhysicsWorld.defaultWorld;

        _body = world.CreateBody();
        _shape = _body.CreateShape(CircleGeometry.defaultGeometry);

        // Body와 Shape 모두에 UserData 부착 가능
        _body.userData = UserData;
        _shape.userData = UserData;
    }

    private void OnDisable()
    {
        _body.Destroy();
    }
}
```

## Raycast 쿼리

```csharp
public class CastRayQuery : MonoBehaviour
{
    private PhysicsWorld _world;

    private void OnEnable()
    {
        _world = PhysicsWorld.Create();
        _world.CreateBody(new PhysicsBodyDefinition { position = Vector2.up * 4f })
            .CreateShape(CircleGeometry.defaultGeometry);
    }

    private void Update()
    {
        using var results = _world.CastRay(
            new PhysicsQuery.CastRayInput {
                origin = Vector2.zero,
                translation = Vector2.up * 10f
            },
            PhysicsQuery.QueryFilter.Everything);

        if (results.Length == 0) return;

        var hitPoint = results[0].point;
        _world.DrawLine(Vector2.zero, hitPoint, Color.blue);
        _world.DrawPoint(Vector2.zero, 10f, Color.green);
        _world.DrawPoint(hitPoint, 10f, Color.red);
    }

    private void OnDisable() => _world.Destroy();
}
```

## Geometry Cast 쿼리

```csharp
public class CastGeometryQuery : MonoBehaviour
{
    private PhysicsWorld _world;

    private void OnEnable()
    {
        _world = PhysicsWorld.Create();
        _world.CreateBody(new PhysicsBodyDefinition { position = Vector2.up * 4f })
            .CreateShape(CircleGeometry.defaultGeometry);
    }

    private void Update()
    {
        var geometry = PolygonGeometry.CreateBox(Vector2.one);
        var castTranslation = Vector2.up * 10f;

        using var results = _world.CastGeometry(
            geometry, castTranslation,
            PhysicsQuery.QueryFilter.Everything);

        if (results.Length == 0) return;

        var hit = results[0];
        var hitCentroid = Vector2.Lerp(Vector2.zero, castTranslation, hit.fraction);

        _world.DrawLine(Vector2.zero, hit.point, Color.blue);
        _world.DrawPoint(Vector2.zero, 10f, Color.green);
        _world.DrawPoint(hit.point, 10f, Color.yellow);
        _world.DrawGeometry(geometry, Vector2.zero, Color.green);
        _world.DrawGeometry(geometry, hitCentroid, Color.yellow);
    }

    private void OnDisable() => _world.Destroy();
}
```

## Job에서 배치 Raycast

```csharp
using Unity.Collections;
using Unity.Jobs;

public class PhysicsQueryJob : MonoBehaviour
{
    [SerializeField] private int _rayCount = 100;

    private PhysicsWorld _world;

    private void OnEnable()
    {
        _world = PhysicsWorld.Create();
        // ... 월드에 바디/셰이프 생성 ...
    }

    private void Update()
    {
        var rayInputs = new NativeArray<PhysicsQuery.CastRayInput>(_rayCount, Allocator.TempJob);
        for (var i = 0; i < _rayCount; i++)
        {
            rayInputs[i] = new PhysicsQuery.CastRayInput
            {
                origin = Vector2.zero,
                translation = new Vector2(Mathf.Cos(i * 0.1f), Mathf.Sin(i * 0.1f)) * 10f
            };
        }

        var hitPoints = new NativeArray<Vector2>(_rayCount, Allocator.TempJob);

        var job = new BatchRaycastJob
        {
            World = _world,
            RayInputs = rayInputs,
            HitPoints = hitPoints
        };

        job.Schedule(_rayCount, 32).Complete();

        // 결과 사용
        for (var i = 0; i < _rayCount; i++)
        {
            if (hitPoints[i] != Vector2.zero)
                _world.DrawPoint(hitPoints[i], 5f, Color.red);
        }

        rayInputs.Dispose();
        hitPoints.Dispose();
    }

    private void OnDisable() => _world.Destroy();

    // CastRay 반환: NativeArray<PhysicsQuery.WorldCastResult> (WorldCastRayResult 아님)
    struct BatchRaycastJob : IJobParallelFor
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
}
```

## Transform Write Mode

```csharp
public class TransformWrite : MonoBehaviour
{
    public PhysicsBody.TransformWriteMode TransformWriteMode = PhysicsBody.TransformWriteMode.Off;

    private PhysicsWorld _world;

    private void OnEnable()
    {
        _world = PhysicsWorld.Create();
        CreateArea();

        var body = _world.CreateBody(new PhysicsBodyDefinition
        {
            transformWriteMode = TransformWriteMode,
            type = PhysicsBody.BodyType.Dynamic,
            position = transform.position
        });

        // Transform 쓰기 대상 지정 필수!
        body.transformObject = transform;

        body.CreateShape(
            new CircleGeometry { radius = 1f },
            new PhysicsShapeDefinition {
                surfaceMaterial = new PhysicsShape.SurfaceMaterial { bounciness = 1f }
            }
        );
    }

    private void OnDisable() => _world.Destroy();
    private void CreateArea() { /* ... */ }
}
```

## Transform Plane (XY/XZ/ZY)

```csharp
public class TransformPlaneWrite : MonoBehaviour
{
    public PhysicsWorld.TransformPlane TransformPlane = PhysicsWorld.TransformPlane.XY;
    public Vector2 LinearVelocity = Vector2.one * 5f;
    public float AngularVelocity = 90f;

    private PhysicsWorld _world;

    private void OnEnable()
    {
        _world = PhysicsWorld.Create(new PhysicsWorldDefinition
        {
            transformPlane = TransformPlane,
            gravity = Vector2.zero,
            drawThickness = 3f
        });
        CreateArea();

        var body = _world.CreateBody(new PhysicsBodyDefinition
        {
            transformWriteMode = PhysicsBody.TransformWriteMode.Current,
            type = PhysicsBody.BodyType.Dynamic,
            position = transform.position,
            linearVelocity = LinearVelocity,
            angularVelocity = AngularVelocity
        });

        body.transformObject = transform;

        body.CreateShape(
            new CircleGeometry { radius = 1f },
            new PhysicsShapeDefinition {
                surfaceMaterial = new PhysicsShape.SurfaceMaterial { bounciness = 1f, friction = 0f }
            }
        );
    }

    private void OnDisable() => _world.Destroy();

    private void CreateArea()
    {
        var groundBody = _world.CreateBody();
        // Gizmo가 Transform의 depth에서 그려지도록 설정
        groundBody.transformObject = transform;
        groundBody.transformWriteMode = PhysicsBody.TransformWriteMode.Off;

        using var points = new NativeList<Vector2>(Allocator.Temp)
        {
            new(-4f, 4f), new(4f, 4f), new(4f, -4f), new(-4f, -4f)
        };
        groundBody.CreateChain(new ChainGeometry(points.AsArray()), PhysicsChainDefinition.defaultDefinition);
    }
}
```

## PhysicsComposer로 복합 셰이프

```csharp
public class PhysicsComposerGeometry : MonoBehaviour
{
    private PhysicsWorld _world;

    private void OnEnable()
    {
        _world = PhysicsWorld.Create();

        var composer = PhysicsComposer.Create(Allocator.Temp);

        var circleGeometry = new CircleGeometry { radius = 2f };
        var capsuleGeometry = new CapsuleGeometry {
            center1 = Vector2.down, center2 = Vector2.up, radius = 0.5f
        };

        composer.AddLayer(circleGeometry, PhysicsTransform.identity, PhysicsComposer.Operation.OR);
        composer.AddLayer(capsuleGeometry, PhysicsTransform.identity, PhysicsComposer.Operation.XOR);

        using var outputGeometry = composer.CreatePolygonGeometry(
            vertexScale: Vector2.one, Allocator.Temp);

        composer.Destroy();

        var body = _world.CreateBody();
        using var shapes = body.CreateShapeBatch(
            outputGeometry, PhysicsShapeDefinition.defaultDefinition);
    }

    private void OnDisable() => _world.Destroy();
}
```

## PhysicsDestructor - Slice

```csharp
public class PhysicsDestructorSlice : MonoBehaviour
{
    private PhysicsWorld _world;

    private void OnEnable()
    {
        _world = PhysicsWorld.Create();

        // 아웃라인 버텍스에서 PolygonGeometry 생성
        var outlineVertices = new[] {
            new Vector2(-2f, -2f), new Vector2(-2f, 2f),
            new Vector2(2f, 2f), new Vector2(2f, -2f)
        };
        using var polygonGeometries = PolygonGeometry.CreatePolygons(
            outlineVertices, PhysicsTransform.identity, Vector2.one);

        var targetGeometry = new PhysicsDestructor.FragmentGeometry(
            PhysicsTransform.identity, polygonGeometries);

        // 레이를 따라 슬라이스
        var sliceResult = PhysicsDestructor.Slice(
            targetGeometry,
            rayOrigin: Vector2.zero,
            rayTranslation: new Vector2(20f, 10f),
            Allocator.Temp);

        if (sliceResult.leftGeometry.IsCreated)
        {
            var leftBody = _world.CreateBody(new PhysicsBodyDefinition {
                type = PhysicsBody.BodyType.Dynamic, position = new Vector2(-1f, 0f)
            });
            using var shapes = leftBody.CreateShapeBatch(
                sliceResult.leftGeometry, PhysicsShapeDefinition.defaultDefinition);
        }

        if (sliceResult.rightGeometry.IsCreated)
        {
            var rightBody = _world.CreateBody(new PhysicsBodyDefinition {
                type = PhysicsBody.BodyType.Dynamic, position = new Vector2(1f, 0f)
            });
            using var shapes = rightBody.CreateShapeBatch(
                sliceResult.rightGeometry, PhysicsShapeDefinition.defaultDefinition);
        }

        sliceResult.Dispose();
    }

    private void OnDisable() => _world.Destroy();
}
```

## 소유권 패턴 (Component Authoring)

```csharp
public class OwnedPhysicsComponent : MonoBehaviour
{
    [SerializeField] private PhysicsBodyDefinition _bodyDefinition = PhysicsBodyDefinition.defaultDefinition;

    private PhysicsBody _body;
    private int _ownerKey;

    private void OnEnable()
    {
        var world = PhysicsWorld.defaultWorld;

        _bodyDefinition.position = (Vector2)transform.position;
        _body = world.CreateBody(_bodyDefinition);
        _body.transformObject = transform;

        // 소유권 설정 - 한번 설정하면 변경 불가
        _ownerKey = _body.SetOwner(this);

        _body.CreateShape(CircleGeometry.defaultGeometry);
    }

    private void OnDisable()
    {
        if (_body.isValid)
            _body.Destroy(_ownerKey);  // ownerKey 필수
    }
}
```

## 디버그 드로잉

```csharp
public class PhysicsDebugVisualizer : MonoBehaviour
{
    private void OnEnable()
    {
        var world = PhysicsWorld.defaultWorld;
        world.drawThickness = 1.5f;
        world.drawFillAlpha = 0.3f;
    }

    private void Update()
    {
        var world = PhysicsWorld.defaultWorld;

        // 기본 프리미티브
        world.DrawLine(Vector2.zero, new Vector2(30f, 40f), Color.blue);
        world.DrawCircle(new Vector2(30f, 40f), 2f, Color.green);
        world.DrawPoint(new Vector2(-5f, 10f), 3f, Color.yellow);

        // 지오메트리 드로잉
        var circleGeometry = new CircleGeometry { radius = 3f };
        var capsuleGeometry = new CapsuleGeometry {
            center1 = Vector2.down, center2 = Vector2.up, radius = 2f
        };
        var polygonGeometry = PolygonGeometry.CreateBox(
            size: new Vector2(3f, 4f), radius: 0.5f);

        var physicsTransform = new PhysicsTransform { position = new Vector2(5f, 6f) };

        world.DrawGeometry(circleGeometry, physicsTransform, Color.blue);
        world.DrawGeometry(capsuleGeometry, physicsTransform, Color.green);
        world.DrawGeometry(polygonGeometry, physicsTransform, Color.magenta);

        // 5초간 지속
        world.DrawGeometry(circleGeometry, physicsTransform, Color.blue, lifetime: 5f);
    }
}
```

## 래퍼 컴포넌트 패턴

Extras 패키지 없이 자체 컴포넌트를 만드는 패턴:

```csharp
[DisallowMultipleComponent]
public class PhysicsBodyComponent : MonoBehaviour
{
    [SerializeField] private PhysicsBodyDefinition _definition = PhysicsBodyDefinition.defaultDefinition;
    [SerializeField] private PhysicsUserData _userData;

    public PhysicsBody Body => _body;
    private PhysicsBody _body;
    private int _ownerKey;

    private void OnEnable()
    {
        var world = PhysicsWorld.defaultWorld;

        _definition.position = PhysicsMath.ToPosition2D(
            transform.position, world.transformPlane);
        _definition.rotation = new PhysicsRotate(
            PhysicsMath.ToRotation2D(transform.rotation, world.transformPlane));

        _body = world.CreateBody(_definition);
        if (_body.isValid)
        {
            _body.transformObject = transform;
            _body.userData = _userData;
            _ownerKey = _body.SetOwner(this);
        }
    }

    private void OnDisable()
    {
        if (_body.isValid)
        {
            _body.Destroy(_ownerKey);
            _body = default;
            _ownerKey = 0;
        }
    }
}
```
