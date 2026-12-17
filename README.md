# Jeomseon Unity Ownership

한국어 | [English](README.en.md)

획득 완료된 리소스의 교체·소유권 양도·해제를 통일합니다. Source Generator가 partial Component의 필드에 안전한 접근 경로를 생성합니다.

## 빠르게 시작하기

도메인 Managed Attribute 선언 → 생성 Set 메서드로 handle 전달 → getter로 borrow → 필요시 Take로 양도 또는 domain Retain → 교체/owner GameObject 파괴 시 해제.

전체 샘플 코드: [OwnershipBasicUsageSample.cs](Samples~/BasicUsage/OwnershipBasicUsageSample.cs).

```csharp
using System;
using UnityEngine;

namespace Jeomseon.Unity.Ownership.Samples.BasicUsage
{
    [AttributeUsage(AttributeTargets.Field)]
    internal sealed class ManagedDemoResourceAttribute : ManagedResourceAttribute
    {
    }

    public partial class OwnershipBasicUsageSample : MonoBehaviour
    {
        [ManagedDemoResource] private DemoHandle _statusHandle;
        private int _created;
        private int _disposed;

        private void Start() => Replace();

        private void Replace() => SetStatus(new DemoHandle($"Resource #{++_created}", () => _disposed++));

        private void Clear() => SetStatus(null);

        private void OnGUI()
        {
            GUILayout.BeginArea(new Rect(20f, 20f, 460f, 180f), GUI.skin.box);
            GUILayout.Label("Ownership Source Generator — Basic Usage");
            GUILayout.Label($"Borrowed value: {Status ?? "<none>"}");
            GUILayout.Label($"Created: {_created}   Disposed: {_disposed}");
            if (GUILayout.Button("Replace owned resource")) Replace();
            if (GUILayout.Button("Clear owned resource")) Clear();
            GUILayout.Label("Stop Play Mode or delete this object to test host disposal.");
            GUILayout.EndArea();
        }

        public sealed class DemoHandle : IOwnershipHandle<string>
        {
            private Action _release;
            public DemoHandle(string value, Action release) { Value = value; _release = release; }
            public string Value { get; }
            public bool IsValid => _release != null;
            public void Dispose() { var release = _release; _release = null; release?.Invoke(); }
        }
    }
}
```

## 계약과 주의사항

기존 OnDestroy는 수정하지 않습니다. Host는 Component 개별 파괴가 아닌 같은 GameObject 수명을 따릅니다. Analyzer는 지원하는 구문·소스 범위의 진단이며 전체 프로그램의 안전성 증명이 아닙니다.

## 요구 사항

- Unity `6000.6.0f1`
- 패키지: `com.jeomseon.unity.ownership` `0.1.0`

## 설치

프로젝트 `Packages/manifest.json`의 기존 dependencies와 registry를 유지하면서 다음 항목을 병합합니다.

```json
{
  "scopedRegistries": [
    {
      "name": "OpenUPM",
      "url": "https://package.openupm.com",
      "scopes": [
        "com.jeomseon"
      ]
    }
  ],
  "dependencies": {
    "com.jeomseon.unity.ownership": "0.1.0"
  }
}
```

또는 Package Manager의 **Install package from git URL**을 사용합니다:

```text
https://github.com/jeomseon0516/Unity.Ownership.git#v0.1.0
```

## API 사용과 상세 설명

Addressables와 GameObject Pooling처럼 획득 방식이 다른 리소스의 **교체·양도·해제** 수명을 통일하는
도메인 중립 계약입니다.

- `IOwnershipHandle<T>`: 획득이 끝난 값과 정확히 한 번의 해제 책임
- `OwnershipSlot<T>`: 새 handle 대입 시 이전 handle 자동 해제, `Take()`로 명시적 소유권 양도
- `OwnershipLifetimeHost`: owner GameObject 파괴 시 등록된 handle 일괄 해제
- `[ManagedResource]` 파생 어트리뷰트: partial `Component`의 리소스 필드에 값 getter와 안전한
  `Set{Name}`/`Clear{Name}` 메서드를 Source Generator로 생성
- Analyzer: `partial` 누락(`JMO1010`), 잘못된 handle(`JMO1011`), 지원하지 않는 owner(`JMO1012`)를
  컴파일 오류로 진단합니다. borrowed 선언(`JMO1020`), persistent 저장(`JMO1021`), 반환(`JMO1022`),
  collection 저장·closure capture(`JMO1023`)를 경고합니다.
- 생성 이름은 필드의 모든 앞쪽 밑줄을 제거하고 첫 글자를 대문자로 바꿉니다. 따라서 `_status`,
  `status`, `__status`는 모두 `Status`가 됩니다. 관리 필드끼리 같은 이름으로 정규화되거나 사용자가
  작성한 멤버가 생성 이름을 이미 사용하면 `JMO1014` 오류를 보고하고, 중복 멤버 컴파일 오류가
  연쇄되지 않도록 충돌 필드의 코드는 생성하지 않습니다.
  로컬 borrowed 값이 `await` 경계를 넘어 사용되면 `JMO1024`로 경고합니다.
  서로 다른 조건 분기의 대입과 조건식·null 병합식도 borrowed 출처로 추적합니다.
  반복문과 예외 분기의 가능한 대입도 합치며, `await` 이후 확정 재대입은 이전 borrow 경고를 제거합니다.
  소스가 보이는 메서드가 매개변수를 저장·반환·컬렉션 저장·캡처하면, borrowed 인자 전달을
  `JMO1025`로 경고합니다. 즉시 소비 매개변수에는 `[DoesNotCapture]`를 선언할 수 있으며 실제 구현이
  계약을 위반하면 `JMO1013` 컴파일 오류가 발생합니다.

정적 Registry를 사용하지 않습니다. 도메인 패키지가 이미 제공하는 lease/handle을 생성 코드가 직접
보관하므로, ownership 전용 Wrapper도 필요하지 않습니다. Getter로 얻은 값은 owner에게 빌린 참조입니다.

```csharp
public partial class EnemyView : MonoBehaviour
{
    [ManagedPooledObject] private GameObject _enemy;

    public void Spawn(GameObjectPoolHandle pool) => SetEnemy(pool.SpawnOwned());
    public GameObject BorrowEnemy() => Enemy;
}
```

생성된 setter는 같은 GameObject의 `OwnershipLifetimeHost`에 handle을 등록합니다. 기존 `OnDestroy`
메서드는 수정하거나 대체하지 않습니다. 생성된 `Take{Name}()`은 해제하지 않고 ownership을 호출자에게
이동합니다. Addressables 단일 asset과 collection은 `Retain{Name}()`으로 독립 lease를 만들 수 있습니다.
여러 handle 종류를 받을 수 있는 필드에서 잘못된 Take를 호출하면 소유권을 분리하기 전에 예외가 발생합니다.

```csharp
private void InspectNow([DoesNotCapture] Sprite sprite)
{
    Debug.Log(sprite.name); // 이 메서드 밖에 보관하지 않는 계약
}
```

의도적으로 owner와 같은 수명 안에서 borrowed 값을 전달하는 예외는 표준 suppression으로 근거를
코드에 남깁니다. 별도 no-op Wrapper는 제공하지 않습니다.

```csharp
[SuppressMessage("Ownership", "JMO1022",
    Justification = "호출자가 이 owner와 같은 수명에 묶여 있습니다.")]
public Sprite BorrowPortrait() => Portrait;
```

## 샘플 실행

**Package Manager > Samples**에서 예제를 Import합니다. 포함된 Scene 또는 Editor 도구를 열고 필요한 Setup 메뉴를 먼저 실행합니다.

- [Basic Usage](Samples~/BasicUsage/README.md)
  - [OwnershipBasicUsage](Samples~/BasicUsage/OwnershipBasicUsage.unity)

## 테스트

[테스트 코드](Tests)

manifest의 `testables`에 패키지 ID를 추가하고 Unity Test Runner의 관련 EditMode/PlayMode 어셈블리를 실행합니다.

## 추가 문서

[전체 코드 지도와 패키지 구성](Documentation~/Overview.md)
- [Changelog](CHANGELOG.md)

## 라이선스

[License](LICENSE.md)
