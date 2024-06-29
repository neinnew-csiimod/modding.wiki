공식 위키 원글: [ECS - Entity Component System](https://cs2.paradoxwikis.com/ECS_-_Entity_Component_System)

<sub>2024년 6월 7일 리버전. 2024년 6월 28일에 마지막으로 확인함.</sub>

***
Unity ECS는 데이터 지향 기술 스택입니다. ECS는 게임 요소들을 효율적인 컴포넌트로 조직하여 특히 바쁜 화면 상황에서 반응성을 향상시킵니다.

이 [커뮤니티 제작 가이드](https://cs2.paradoxwikis.com/Community-Made_Guides)는 ECS가 무엇인지 이해하도록 돕는 것을 목표로 합니다. ECS가 이전 프로그래밍 방식과 어떻게 다른지, 그리고 ECS가 게임과 모딩에 어떻게 통합되는지에 대해서.

## 정의

이 가이드와 함께 ECS 개념에 대한 [Unity의 문서](https://docs.unity3d.com/Packages/com.unity.entities@1.0/manual/concepts-intro.html)를 꼭 확인하세요!

### 엔티티

엔티티를 게임의 기본 빈 상자로 생각하세요. 그것은 게임에 있는 요소에 대한 정보(컴포넌트)를 담는 컨테이너와 같습니다. Unity는 데이터를 효율적으로 조직하기 위해 엔티티를 사용함으로서 게임을 부드럽게 실행되도록 만듭니다.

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

버퍼 컴포넌트는 **`IBufferElementData`** 인터페이스를 구현하는 타입입니다. 버퍼는 배열이나 데이터의 연속을 보유하는 다른 유형의 컴포넌트입니다. 엔터티 당 한 번만 부착할 수 있는 표준 컴포넌트와는 반대입니다.

버퍼를 컴포넌트의 동적 목록으로 생각하세요. 게임 내 버퍼의 좋은 예는 `Game.Economy.Resources`입니다. 이는 엔티티(예: 산업용 건물)가 가지고 있는 자원이 각각 얼마나 있는 지를 저장하는 데 사용됩니다. 엔터티에 연결된 버퍼 배열의 요소 수에는 제한이 없습니다. 이는 게임이나 모드가 버퍼를 조작하는 방식에 따라 예시의 건물이 요소를 0개, 2개 또는 심지어 40개도 가질 수 있다는 것을 의미합니다.

### 시스템


시스템은 게임의 특정 기능을 처리하는 관리자와 같습니다. 시스템은 다른 데이터의 조각(컴포넌트)들이 서로 어떻게 상호작용하는지를 결정합니다.

시스템은 시티즈 스카이라인 2의 필수적인 부분이며, 게임에서 일어나는 대부분의 일은 시스템을 통해 이루어집니다. 그리고 모드는 자신만의 시스템을 만들 수 있습니다. 이에 대해 더 자세히 알아보려면 [Systems](https://cs2.paradoxwikis.com/Systems) 가이드를 확인하세요.

## 시티즈 1에서 ECS로

기존에는, 게임 오브젝트에 대한 데이터와 정보가 오브젝트/클래스 자체에 직접 저장되었습니다. 이는 특히 어디에서든 많은 일이 일어나는 시뮬레이션 게임에서 모드를 통한 커스텀을 더 어렵게 만들고 엔진이 모든 정보를 처리할 수 있는 속도를 제한했습니다. 이것이 어떻게 결과적으로 나쁜 코딩 습관인 클래스가 한 번에 너무 많은 일을 하는 것을 만들어 내는지는 말할 것도 없습니다.

이제는, ECS에 데이터와 정보가 "**컴포넌트**"라고 불리는 작은 조각들로 분할니다. 그런 다음 이러한 컴포넌트는 엔티티에 연결되어 엔티티가 게임과 상호 작용하는 방식을 형성합니다.

For example, if you want your custom object to have a location in the world, previously you would add the {x, y, z} coordinates directly in the object's class. Well, now you can just use the Transform component provided by the game, which is a struct, and attach it to any entity in the game, allowing the component to hold that information for the entity so it's used by systems that utilize the component. Another example when modding existing entities is attaching a custom component to an entity. That custom component can hold any information that your mod needs, like the default value of the electricity consumption of that entity. This example would allow you to keep track of the base value in order to apply a percentage change to the "base" value without losing it when you apply your edits to the ElectricityConsumer component's data.

예를 들어, 만약 나의 커스텀 오브젝트가 월드에서 위치를 갖게 하고 싶다면 이전에는 오브젝트의 클래스에 직접적으로 {x, y, z} 좌표를 추가해야 했습니다. 흠, 이제는 그냥 게임에서 제공하는 **`struct`**인 `Transform` 컴포넌트를 사용할 수 있습니다. 그리고 이 컴포넌트를 게임의 아무 엔티티에 붙입니다. 이는 컴포넌트가 엔티티에 대해 정보를 가지고 있게 허용하므로 엔티티를 그 컴포넌트를 사용하는 시스템에서 사용될 수 있게 합니다. 기존 엔티티가 수정되는 또다른 예는 커스텀 컴포넌트를 엔티티에 붙이는 상황입니다. 해당 커스텀 컴포넌트는 당신의 모드가 필요로 하는 어떤 정보든 가질 수 있습니다. 예를 들어 엔티티의 전기 소모 기본값처럼. 이 예를 사용하면 **`ElectricityConsumer`** 컴포넌트의 데이터에 편집 내용을 적용할 때 기본 값을 잃지 않고 "기본" 값에 백분율 변경을 적용하기 위해 기본 값을 추적할 수 있습니다.