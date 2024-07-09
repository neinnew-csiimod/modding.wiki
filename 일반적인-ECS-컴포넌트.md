공식 위키 원글: [Common ECS Components](https://cs2.paradoxwikis.com/Common_ECS_Components)

<sub>2024년 6월 7일 리비전. 2024년 7월 9일에 마지막으로 확인함.</sub>

***

> [!NOTE]
> 이 문서에서는 독자가 Unity ECS에 대한 배경지식을 가지고 있다고 가정합니다. 자세한 내용은 [ECS - Entity Component System](https://github.com/neinnew-csiimod/modding/wiki/ECS-%E2%80%90-Entity-Component-System)<sup>[원문](https://cs2.paradoxwikis.com/ECS_-_Entity_Component_System)</sup>을 확인하세요.

시티즈 스카이라인 시스템 전반에 걸쳐 사용되는 ECS 컴포넌트는 게임 내 엔티티의 수명 주기를 이해하는 데 핵심입니다. 이 [커뮤니티 제작 가이드](https://cs2.paradoxwikis.com/Community-Made_Guides)는 이러한 컴포넌트에 대한 개요를 제공하는 것을 목표로 합니다.

## 일반적인 컴포넌트 개요

이 문단에서 논의할 컴포넌트는 `Game.Common` 네임스페이스에 있습니다. `CleanUpSystem`에 의해 각 프레임의 끝에서 청소되는 컴포넌트는 그처럼 마킹됩니다. `CleanUpSystem` 및 `PrepareCleanUpSystem`은 ["Clean Up" 시스템](https://github.com/neinnew-csiimod/modding/wiki/_new#clean-up-%EC%8B%9C%EC%8A%A4%ED%85%9C)에 설명되어 있습니다.

<table><thead>
  <tr>
    <th rowspan="2">컴포넌트</th>
    <th rowspan="2">타입</th>
    <th rowspan="2">클린업?</th>
    <th rowspan="2">설명</th>
    <th colspan="3">속성</th>
  </tr>
  <tr>
    <th>이름</th>
    <th>타입</th>
    <th>설명</th>
  </tr></thead>
<tbody>
  <tr>
    <td>Applied</td>
    <td>Component</td>
    <td>○</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>BatchesUpdated</td>
    <td>Component</td>
    <td>○</td>
    <td>그래픽이 업데이트될 필요가 있는 엔터티에 추가됩니다.</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Created</td>
    <td>Component</td>
    <td>○</td>
    <td>새로 생성된 엔티티에 추가됩니다.</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Deleted</td>
    <td>Component</td>
    <td>○*</td>
    <td>

최근에 삭제되었거나 삭제되어야 하는 엔티티에 추가됩니다. 예를 들어 `HouseholdAndCitizenRemoveSystem`은:
- 가구의 거주자 및 재산(자동차)을 삭제 대상으로 마킹
- 거주지로부터 임차인으로서의 해당 가구를 삭제 

_*참고:_ `Event` 컴포넌트가 부착된 경우에만 클린업됩니다. `CleanUpSystem`이 관련된 엔티티를 삭제합니다.
    </td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Destroyed</td>
    <td>Component</td>
    <td>✗</td>
    <td>파괴된 구조물을 나타내는 엔티티에 추가됩니다. 예를 들어, 무너진 건물.</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>EffectsUpdated</td>
    <td>Component</td>
    <td>○</td>
    <td>오브젝트의 업데이트된 시각 효과를 렌더링해야 하는 엔티티에 추가됩니다.</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Event</td>
    <td>Component</td>
    <td>✗</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Native</td>
    <td>Component</td>
    <td>✗</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Overridden</td>
    <td>Component</td>
    <td>✗</td>
    <td>

일반적으로 다른 오브젝트나 네트워크와 충돌하지만 영구적으로 삭제되거나 제거되지는 않는 오브젝트에 적용됩니다. 이런 오브젝트는 게임 중 DevUI를 통해 `ShowMarkers`가 활성화되지 않는 한 보여지지 않습니다. 나무와 야생 수풀은 overridden되면 빠르게 유체 크기로 되돌아갑니다. 충돌하는 오브젝트나 네트워크가 제거된다면 오브젝트를 드러내기 위해 overridden 컴포넌트가 제거될 것입니다.
    </td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Owner</td>
    <td>Component</td>
    <td>✗</td>
    <td>엔티티의 소유자를 나타내는 데 사용됩니다. 예를 들어, 자동차를 소유하는 시민을 표현하는 엔티티.</td>
    <td><code>m_Owner</code></td>
    <td><code>Entity</code></td>
    <td>특정 엔티티의 소유자입니다.</td>
  </tr>
  <tr>
    <td>PathfindUpdated</td>
    <td>Component</td>
    <td>✗</td>
    <td>도로 차선에 대한 패스파인딩 매개변수가 업데이트되면 추가됩니다.</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2">PointOfInterest</td>
    <td rowspan="2">Component</td>
    <td rowspan="2">✗</td>
    <td rowspan="2"></td>
    <td><code>m_Position</code></td>
    <td><code>float3</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>m_IsValid</code></td>
    <td><code>bool</code></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2">PseudoRandomSeed</td>
    <td rowspan="2">Component</td>
    <td rowspan="2">✗</td>
    <td rowspan="2">

일부 엔티티에는 이벤트 생성을 위한 랜덤 시드가 달려있습니다. 이 컴포넌트는 해당 시드를 포함하고 있으며 이를 사용하여 [Unity.Mathematics.Random](https://docs.unity3d.com/Packages/com.unity.mathematics@1.3/api/Unity.Mathematics.Random.html) 인스턴스를 생성합니다. 예를 들어, 게임의 조명은 이 컴포넌트를 사용하여 언제 점등해야 하는지, 얼마나 밝아야 하는지를 결정합니다. 이 컴포넌트에는 다양한 시나리오에 대해 숫자를 어떻게 생성해야 하는 지와 관련된 `static readonly` 프로퍼티들("reasons"로 라벨링됨)이 있습니다. 이 숫자들은 컴포넌트 `GetRandom` 메서드에 전달됩니다. 이러한 프로퍼티의 목록이 아래 접힌 부분에 있습니다:
<details> <summary><b>PseudoRandom Generator Reasons</b></summary>

- kEffectCondition
- kSubObject
- kSecondaryObject
- kSplitEdge
- kEdgeNodes
- kColorVariation
- kBuildingState
- kSubLane
- kDummyPassengers
- kLightState
- kBrightnessLimit
- kDrivingStyle
- kFlowOffset
- kMeshGroup
- kCollapse
- kDummyName
- kTemperatureLimit
- kAreaBorder

</details>
    </td>
    <td><code>m_Seed</code></td>
    <td><code>ushort</code></td>
    <td>사용되는 랜덤 시드.</td>
  </tr>
    <td></td>
    <td></td>
    <td></td>
  <tr>
  </tr>
  <tr>
    <td>RandomLocalizationIndex</td>
    <td>BufferElement</td>
    <td>✗</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Target</td>
    <td>Component</td>
    <td>✗</td>
    <td></td>
    <td><code>m_Target</code></td>
    <td><code>Entity</code></td>
    <td></td>
  </tr>
  <tr>
    <td>Terrain</td>
    <td>Component</td>
    <td>✗</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="5">TimeData</td>
    <td rowspan="5">Component</td>
    <td rowspan="5">✗</td>
    <td rowspan="5"></td>
    <td><code>m_FirstFrame</code></td>
    <td><code>uint</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>m_StartingYear</code></td>
    <td><code>int</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>m_StartingMonth</code></td>
    <td><code>byte</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>m_StartingHour</code></td>
    <td><code>byte</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>m_StartingMinutes</code></td>
    <td><code>byte</code></td>
    <td></td>
  </tr>
  <tr>
    <td>Updated</td>
    <td>Component</td>
    <td>○</td>
    <td>

단순한 시각적 변경이 아닌 컴포넌트가 변경된 엔티티에 적용됩니다. 포함: 트랜스폼 위치 변경, overridden, CullingInfo, Leveling Up, Attached to roads 등. 업데이트는 모든 하위 요소가 파괴되고 재생성됨을 일으킵니다.
    </td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</tbody>
</table>

## "Clean Up" 시스템

각 프레임에서, `CleanUpSystem` 및 `PrepareCleanUpSystem`은 특정 컴포넌트를 실행하고 제거합니다.

### PrepareCleanUpSystem

`PrepareCleanUpSystem`은 `MainLoop` 시스템 업데이트 단계([시스템 업데이트 단계](https://github.com/neinnew-csiimod/modding/wiki/%EC%8B%9C%EC%8A%A4%ED%85%9C#%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8-%EB%8B%A8%EA%B3%84)<sup>[원문](https://cs2.paradoxwikis.com/Systems#Update_Phases)</sup> 참고) 직후에 실행됩니다. 이 시스템은 `Deleted` 및 `Event` 컴포넌트가 모두 있는 모든 엔티티를 클린업으로 마킹하고 위 표에 있는 나머지 모든 클린업 컴포넌트도 마킹합니다.

### CleanUpSystem

`CleanUpSystem`은 (MainLoop 및 UI 업데이트 단계 이후인)`CleanUp` 시스템 업데이트 단계 중에 실행됩니다. 이 시스템은 "Deleted&Event"로 마킹된 모든 엔티티를 가져와서 삭제합니다. 다른 마킹된 컴포넌트는 단순히 제거됩니다.

