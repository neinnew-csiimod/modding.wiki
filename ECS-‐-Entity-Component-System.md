공식 위키 원글: [ECS - Entity Component System](https://cs2.paradoxwikis.com/ECS_-_Entity_Component_System)

<sub>2024년 6월 7일 리비전. 2024년 7월 2일에 마지막으로 확인함.</sub>

***
Unity ECS는 데이터 지향 기술 스택입니다. ECS는 게임 요소들을 효율적인 컴포넌트로 조직하여 특히 바쁜 화면 상황에서 반응성을 향상시킵니다.

이 [커뮤니티 제작 가이드](https://cs2.paradoxwikis.com/Community-Made_Guides)는 ECS가 무엇인지 이해하도록 돕는 것을 목표로 합니다. ECS가 이전 프로그래밍 방식과 어떻게 다른지, 그리고 ECS가 게임과 모딩에 어떻게 통합되는지에 대해서.

## 정의

이 가이드와 함께 ECS 개념에 대한 [Unity의 문서](https://docs.unity3d.com/Packages/com.unity.entities@1.0/manual/concepts-intro.html)를 꼭 확인하세요!

### 엔티티

엔티티를 게임의 기본 빈 상자로 생각하세요. 엔티티는 게임에 있는 요소에 대한 정보(컴포넌트)를 담는 컨테이너와 같습니다. Unity는 데이터를 효율적으로 조직하기 위해 엔티티를 사용함으로서 게임을 부드럽게 실행되도록 만듭니다.

예를 들자면, 무엇이 그냥 엔티티를 하나의 건물로 만드는 지는 엔티티에 대한 어떤 특정한 정의가 아니며, "엔티티 타입"이나 그런 것 같은 것은 없습니다. 특히 CS2의 경우 건물 엔티티는 좀 더 많은  구체적인 컴포넌트들 중에서 `Building`, `Transform`, `Lot`, `PrefabRef`와 같은 특정 **컴포넌트** 집합을 갖는 것이 특징입니다. 이러한 컴포넌트 집합이 게임의 시스템들에게 엔티티로 어떤 작업을 수행해야 할 지 알게 해주는 것입니다.

### 컴포넌트

Unity의 컴포넌트는 엔티티의 특정 속성이나 동작을 정의하는 정보 조각과 같습니다. 컴포넌트는 엔티티의 빌딩 블록 역할을 합니다. 각 컴포넌트는 위치, 속도 또는 소비량과 같은 데이터의 특정 측면을 가지고 있습니다. 다양한 컴포넌트들을 결합함으로서 다양하고 인터랙티브한 게임 요소를 만들 수 있습니다. 데이터를 컴포넌트로 분리하는 것은 효율적인 조직과 유연해진 처리를 가능하게 하여 게임 성능의 개선과 확장성에 기여합니다.

모든 컴포넌트는 `struct` 데이터 타입이어야 합니다.

#### 표준 컴포넌트

표준 컴포넌트는 **`IComponentData`** 인터페이스를 구현하는 타입입니다. 표준 컴포넌트는 부착된 엔티티에 대한 정보를 보유하는 데이터 필드를 선택적으로 가질 수 있습니다.

- 한 컴포넌트는 엔티티 당 한 번만 부착될 수 있습니다.
- 부착된 컴포넌트는 엔티티에서 제거될 수 있습니다.
- 부착된 컴포넌트는 스스로의 값을 바꾸도록 업데이트될 수 있습니다.

#### 공유된 컴포넌트

공유된 컴포넌트는 **`ISharedComponentData`** 인터페이스를 구현하는 타입입니다. 공유된 컴포넌트는 표준 컴포넌트와 비슷하게 동작하지만, [아키타입 청크](https://cs2.paradoxwikis.com/ECS_-_Entity_Component_System#Archetypes)에서 다르게 저장됩니다.

자세한 내용은 [Unity 문서](https://docs.unity3d.com/Packages/com.unity.entities@1.0/manual/components-shared-introducing.html)를 참고하세요.

#### 버퍼 컴포넌트

버퍼 컴포넌트는 **`IBufferElementData`** 인터페이스를 구현하는 타입입니다. 버퍼는 배열이나 데이터의 연속을 보유하는 다른 유형의 컴포넌트입니다. 엔티티 당 한 번만 부착할 수 있는 표준 컴포넌트와는 반대입니다.

버퍼를 컴포넌트의 동적 목록으로 생각하세요. 게임 내 버퍼의 좋은 예는 `Game.Economy.Resources`입니다. 이는 엔티티(예: 산업용 건물)가 가지고 있는 자원이 각각 얼마나 있는 지를 저장하는 데 사용됩니다. 엔티에 연결된 버퍼 배열의 요소 수에는 제한이 없습니다. 이는 게임이나 모드가 버퍼를 조작하는 방식에 따라 예시의 건물이 요소를 0개, 2개 또는 심지어 40개도 가질 수 있다는 것을 의미합니다.

### 시스템

시스템은 게임의 특정 기능을 처리하는 관리자와 같습니다. 시스템은 다른 데이터의 조각(컴포넌트)들이 서로 어떻게 상호작용하는지를 결정합니다.

시스템은 시티즈 스카이라인 2의 필수적인 부분이며, 게임에서 일어나는 대부분의 일은 시스템을 통해 이루어집니다. 그리고 모드는 자신만의 시스템을 만들 수 있습니다. 이에 대해 더 자세히 알아보려면 [Systems](https://cs2.paradoxwikis.com/Systems) 가이드를 확인하세요.

## 시티즈 1에서 ECS로

기존에는, 게임 오브젝트에 대한 데이터와 정보가 오브젝트/클래스 자체에 직접 저장되었습니다. 이는 특히 어디에서든 많은 일이 일어나는 시뮬레이션 게임에서 모드를 통한 커스텀을 더 어렵게 만들고 엔진이 모든 정보를 처리할 수 있는 속도를 제한했습니다. 결과적으로 이것이 어떻게 나쁜 코딩 습관인 클래스가 한 번에 너무 많은 일을 하게 하기를 만들어 내는지는 말할 것도 없습니다.

ECS가 있는 지금은 데이터와 정보가 "**컴포넌트**"라고 불리는 작은 조각들로 분할됩니다. 그런 다음 이러한 컴포넌트는 엔티티에 연결되어 엔티티가 게임과 상호 작용하는 방식을 형성합니다.

예를 들어, 만약 나의 커스텀 오브젝트가 월드에서 위치를 갖게 하고 싶다면 이전에는 오브젝트의 클래스에 직접적으로 {x, y, z} 좌표를 추가해야 했습니다. 흠, 이제는 그냥 게임에서 제공하는 **`struct`** 인 `Transform` 컴포넌트를 사용할 수 있습니다. 그리고 이 컴포넌트를 게임의 아무 엔티티에 붙입니다. 이는 컴포넌트가 엔티티에 대한 정보를 가지고 있게 허용하므로 엔티티가 그 컴포넌트를 사용하는 시스템에서 사용될 수 있게 합니다. 기존 엔티티를 수정하는 또다른 예는 커스텀 컴포넌트를 엔티티에 붙이는 경우입니다. 커스텀 컴포넌트는 그 엔티티의 전기 소모 값과 같이 모드가 필요로 하는 어떤 정보든 가질 수 있습니다. 이 예시에서는 **`ElectricityConsumer`** 컴포넌트의 데이터에 나의 수정 사항들을 적용할 때, 기본 값을 잃지 않고 "기본" 값에 백분율 변경을 적용하기 위해 기본 값을 계속 추적할 수 있게 해줍니다.

## 아키타입

아키타입은 엔티티에 대한 템플릿 또는 청사진입니다. 아키타입은 엔티티가 가질 수 있는 컴포넌트 타입의 특정 조합을 나타냅니다. 아키타입은 유사한 컴포넌트 조합을 가진 엔티티들을 그룹화하여 Unity가 메모리와 처리를 최적화하는 데 도움을 줍니다.

ECS에서 엔티티를 생성하면 Unity는 해당 엔티티의 컴포넌트를 기반으로 엔티티를 아키타입에 할당합니다. 동일한 아키타입을 가진 엔티티는 유사한 컴포넌트 집합을 공유하므로 이들을 총체적으로 처리하는 것이 더 효율적입니다. 이 그룹화를 통해 Unity는 동일한 데이터 구조를 가진 엔티티들에 대해 병렬 작업을 수행할 수 있게 되고 전체적인 시스템 성능을 향상시킬 수 있습니다.

본질적으로 Unity ECS의 아키타입은 컴포넌트 조합에 따라 엔티티를 분류하는 방식으로, 게임 엔진에서 보다 효율적인 데이터 처리와 메모리 활용을 가능하게 합니다.

| <img src="https://cs2.paradoxwikis.com/images/d/de/Archetypes_and_Chunks.png"></img> | <img src="https://cs2.paradoxwikis.com/images/8/87/Archetypes_and_Chunks_-_Detailed.png"></img> |
| ---      | ---       |
| 아키타입 내의 청크 | 청크 안 컴포넌트 분포의 예시 |

아키타입은 컴포넌트의 배열을 포함하는 16kb 데이터 블록인 청크, **`ArchetypeChunk`** 를 사용하여 저장됩니다. 이 컴포넌트의 집합이 "아키타입"을 만드는 것입니다. 엔티티는 기본적으로 해당 청크의 컴포넌트 테이블에 있는 하나의 인덱스입니다.

청크는 하나의 아키타입으로 만들어지므로 청크 안에 저장된 컴포넌트들의 배열은 모두 같은 길이입니다. 그러므로 한 청크에서 어떤 엔티티의 인덱스를 접근하든 항상 같은 컴포넌트 집합을 얻게 됩니다.

이러한 청크들은 CPU 성능에 좋으며 `IJobChunk`를 [구현하는 잡](https://cs2.paradoxwikis.com/index.php?title=IJobChunk&action=edit&redlink=1)에 사용됩니다.

청크가 무엇인지 설명하는 [이 간단한 유튜브 비디오](https://www.youtube.com/watch?v=_VsRD392YIM)를 확인해 보세요.

## 쿼리

모든 엔티티가 컴포넌트들로 구성되었다는 것은 우리가 요청한 컴포넌트 조합과 일치하는 특정 종류의 엔터티를 찾기 위한 쿼리를 만들 수 있게 된다는 것입니다.

예를 들어 다음과 같은 간단한 쿼리를 사용하여 모든 버려진 건물을 가져올 수 있습니다:

```csharp
public partial class MySystem : GameSystemBase
{
	protected override void OnCreate()
	{
		base.OnCreate();

		m_Query = GetEntityQuery(ComponentType.ReadOnly<Building>(), ComponentType.ReadOnly<Abandoned>());
	}
}
```

이에 대한 자세한 정보는 [쿼리 가이드](https://cs2.paradoxwikis.com/Queries)를 확인하세요.

## 사용 예제
컴포넌트와 버퍼를 조작하는 방법은 많습니다. 그에 대해서는 다른 가이드에서 설명하겠습니다.

이 가이드에서는 모든 주거 건물의 전력 소비를 줄이는 시스템이 있는 간단한 예제를 시도할 것입니다.

```csharp
public partial class MySystem : GameSystemBase
{
	private EntityQuery m_Query;

	protected override void OnCreate()
	{
		base.OnCreate();

		// 전기를 소비하는 컴포넌트를 가진 주거 건물을 반환하는 쿼리를 생성합니다.
		// 우리는 임시 또는 삭제된 엔티티로 방해받고 싶지 않기 때문에,
		// 쿼리에서 그러한 컴포넌트를 가진 엔티티를 제외하도록 합니다.
		m_Query = GetEntityQuery(
			ComponentType.ReadOnly<Building>(),
			ComponentType.ReadOnly<ResidentialProperty>(),
			ComponentType.ReadWrite<ElectricityConsumer>(), // 이 컴포넌트를 조작하기를 원하므로 ReadWrite
			ComponentType.Exclude<Temp>(),
			ComponentType.Exclude<Deleted>());

		// 쿼리와 일치하는 엔티티가 적어도 하나 이상 있는 경우에 시스템이 실행되도록 합니다.
		RequireForUpdate(m_Query);
	}

	protected override void OnUpdate()
	{
		// 쿼리에서 모든 ElectricityConsumer 컴포넌트를 가져옵니다.
		// 우리는 현재 Job이 아닌 시스템의 OnUpdate()에 있으므로 Allocator.Temp를 전달합니다. 
		NativeArray<ElectricityConsumer> electricityConsumerArray 
			= m_Query.ToComponentDataArray<ElectricityConsumer>(Allocator.Temp);

		for (int i = 0; i < electricityConsumerArray.Length; i++)
		{
			// 배열에서 컴포넌트 데이터 가져오기
			var electricityConsumer = electricityConsumerArray[i];

			// 전력 소비를 0으로 낮추기
			electricityConsumer.m_WantedConsumption = 0;

			// 컴포넌트 데이터를 다시 배열에 설정
			electricityConsumerArray[i] = electricityConsumer;
		}
		// 업데이트된 컴포넌트를 적용합니다.
		m_Query.CopyFromComponentDataArray(electricityConsumerArray);
	}
}
```

컴포넌트는 `struct`라는 점을 기억하세요. 이는 단순히 필드의 값을 변경하는 것으로는 충분하지 않다는 것을 의미합니다. 변경 사항을 적용하려면 구조체 데이터를 배열로 다시 보내야 합니다.

값을 설정하는 방법이 다르게 수행되는 다른 시나리오가 있으며 이에 대해서는 다른 가이드에서 다룹니다.
