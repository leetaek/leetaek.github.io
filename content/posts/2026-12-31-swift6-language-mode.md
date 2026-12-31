+++
title = "Swift 6 언어 모드 전환기"
date = 2026-12-31T14:50:00+09:00
draft = false
description = "출시 직전에 발견한 설정 초기화 문제로 개발과 출시 환경을 Xcode 27로 통일하고 앱 전체를 Swift 6 언어 모드로 전환한 과정과, 자주 만난 오류 다섯 종류의 해결 방법을 정리했습니다."
tags = ["ios", "swift", "swift6", "concurrency", "claude-code", "새기다"]
categories = ["iOS"]
+++


새기다 2.0.0 출시를 앞두고 Swift 6 전환을 검토하던 중에 이상한 문제를 발견했습니다. 앱을 업데이트하면 일부 설정이 기본값으로 돌아갔습니다. 평소 개발에 쓰던 Xcode 26.3으로 만든 빌드에서는 생기지 않던 문제였습니다.

원인은 컴파일러 버전 차이였습니다.

이 문제를 고치면서 개발과 출시 환경을 Xcode 27로 통일했고, 검토하던 Swift 6 언어 모드 전환도 함께 진행했습니다.

전환을 시작할 때 동시성 경고는 355건이었습니다. 모듈별로 나눠 AI 에이전트에게 맡긴 수정 작업은 약 114분 걸렸습니다. 사전 측정과 계획, 중간에 제가 결정을 내리느라 기다린 시간은 뺀 수치입니다.

## 같은 코드가 컴파일러에 따라 다르게 동작했습니다

문제가 된 설정은 왼손잡이 배치, 손가락 필기 허용, 선택한 펜 색 같은 값이었습니다. 이전 버전에서 바꿔 둔 값이 업데이트 뒤에 기본값으로 돌아가 있었습니다.

로컬에서는 Xcode 26.3(Swift 6.2.4)으로 검증했고, 출시 빌드는 [Xcode Cloud](https://leetaek.github.io/posts/2024-05-23-tuist-xcode-cloud/)에서 Xcode 27(Swift 6.4)로 만들고 있었습니다. 출시 빌드와 같은 Xcode 27로 전체 테스트를 돌렸더니, 로컬에서 통과하던 테스트 2건이 실패했습니다.

설정 저장에는 swift-sharing의 `.appStorage`를 쓰고 있었습니다. 여기에 Codable 값을 저장하려고 [같은 이름의 제네릭 오버로드를 하나 더 만들어 둔 것](https://leetaek.github.io/posts/2024-07-18-tca-codable-appstorage/)이 문제였습니다. `Bool`이나 `Int`처럼 두 오버로드를 모두 적용할 수 있는 타입에서, Swift 6.2.4는 라이브러리의 오버로드를 선택했고 Swift 6.4는 제가 추가한 오버로드를 선택했습니다.

소스 코드는 같았지만 컴파일러 버전에 따라 값을 저장하고 읽는 형식이 달라진 것입니다. 새 빌드는 이전 버전이 `Bool`로 저장한 값을 JSON으로 읽으려다 실패했고, 그 자리에 기본값을 덮어썼습니다.

같은 커밋을 두 Xcode로 빌드해 오브젝트 파일의 심볼을 비교했고, 이전 버전을 설치한 시뮬레이터에 두 빌드를 각각 덮어 설치해 확인했습니다.

오버로드 이름을 바꾸고 이미 바뀐 값을 되돌리는 코드를 넣어 핫픽스로 고쳤습니다.

하지만 비슷한 문제는 언제든 다시 생길 수 있었습니다. 출시와 다른 컴파일러로 검증하는 한, 로컬 테스트가 통과해도 출시 빌드가 똑같이 동작한다고 말할 수 없습니다.

참고로 이 문제는 Xcode 27로 로컬에서 만든 빌드로 확인했습니다. 실제로 App Store에 올라간 바이너리까지 비교하지는 못했습니다.

그래서 두 가지를 정했습니다.

1. 개발과 출시 환경을 Xcode 27로 통일합니다. Xcode 26.x는 지원하지 않습니다.
2. 검토하던 Swift 6 언어 모드 전환을 함께 진행합니다. 그때까지 앱은 언어 모드 5였고, 동시성 검사 대부분이 꺼진 채였습니다.

두 버전의 Xcode를 모두 지원하는 방법도 따져 봤습니다. 동시성 검사를 켜고 두 컴파일러에서 경고 수를 측정해 보니 UI 테스트를 뺀 경고 수는 약 210건과 206건으로 비슷했지만 내용이 달랐습니다. 한쪽에서만 나는 오류가 있었고, 한쪽에서만 의존성 빌드가 실패하는 설정도 있었습니다. 두 버전에 모두 맞추려면 같은 작업을 두 번 해야 해서 Xcode 27로 통일했습니다.

## Swift 6 컴파일러와 Swift 6 언어 모드의 차이

「Swift 6」이라는 말은 두 가지를 가리킵니다.

- **컴파일러 버전**: Swift 6.0, 6.2, 6.4처럼 코드를 컴파일하는 도구의 버전입니다. Xcode를 업데이트하면 함께 들어 있는 컴파일러 버전도 달라집니다. 새기다는 Xcode 27의 Swift 6.4를 씁니다.
- **언어 모드**: 컴파일러에게 코드를 어떤 규칙으로 검사할지 알려 주는 설정입니다(`SWIFT_VERSION`). Swift 6 컴파일러로도 언어 모드 5로 빌드할 수 있고, Xcode를 업데이트한다고 저절로 바뀌지 않습니다.

그래서 Swift 6.x 컴파일러를 쓰고 있어도 언어 모드가 5라면, 이 글에서 다루는 동시성 문제 대부분은 경고조차 나오지 않거나 경고에 그칩니다. 새기다도 Xcode 27로 출시 빌드를 만들면서 언어 모드는 5였습니다.

이 글에서 「Swift 6」은 언어 모드 6을 뜻합니다.

### Swift 6이 검사하는 것

Swift 6 언어 모드에서 가장 크게 달라지는 점은 **데이터 레이스 가능성이 컴파일 오류가 된다**는 것입니다.

데이터 레이스는 둘 이상의 스레드가 같은 메모리에 동기화 없이 동시에 접근하고, 그중 적어도 하나가 값을 변경할 때 생깁니다. 실행 타이밍에 따라 앱이 죽거나 엉뚱한 값이 저장되는데, 재현이 어려워 테스트나 코드 리뷰에서 놓치기 쉽습니다.

Swift 6은 세 가지로 이를 막습니다.

- **격리(isolation)**: 가변 상태는 어느 actor에 속하는지 정해져 있어야 합니다. `@MainActor`, `actor`, 또는 어디에도 속하지 않는 `nonisolated`입니다.
- **Sendable**: 격리 경계 너머로 안전하게 전달할 수 있는 타입임을 나타내는 프로토콜입니다.
- **실행 중 격리 검사**: 컴파일러가 볼 수 없는 경로(SDK 콜백 등)에서 `@MainActor` 코드가 다른 스레드에서 호출되면 실행 중에 멈춥니다(SE-0423).

언어 모드 5에서도 `SWIFT_STRICT_CONCURRENCY = complete`를 켜면 같은 검사를 **경고로** 미리 볼 수 있습니다. 언어 모드 6에서는 그 경고가 오류가 됩니다.

## 전환 과정

### 언어 모드를 먼저 올리지 않은 이유

처음에는 `SWIFT_VERSION`을 바로 6으로 올리고, 나오는 오류를 모듈별로 나눠 고치려 했습니다.

막상 빌드해 보니 모듈별로 작업을 나누기 어려웠습니다. 언어 모드 6에서는 선언 단계의 오류(`static var` 같은 것)에서 모듈 생성이 멈췄고, 함수 본문의 오류는 그걸 고친 다음 빌드에서야 보였습니다. 하위 모듈의 빌드가 실패하면 그 모듈에 의존하는 상위 모듈은 어떤 오류가 있는지조차 확인할 수 없었습니다.

뒤에서 소개할 예제 세 개(`static var`, `@Sendable` 캡처, async 안의 `NSLock`)를 한 모듈에 넣고 빌드해 보면 같은 현상을 재현할 수 있습니다. 처음에는 `static var` 오류 1건만 나옵니다. 그걸 고치고 다시 빌드해야 다른 두 파일의 오류 3건이 보입니다.

![static var를 고치고 다시 빌드하자 다른 파일의 오류 3건이 나왔습니다](/images/swift6-language-mode/swift6-language-mode-with-agents-3-next-errors.jpg)

그래서 순서를 바꿨습니다.

1. 외부 의존성을 뺀, 직접 관리하는 모든 타깃에 `SWIFT_STRICT_CONCURRENCY = complete`와 `SWIFT_UPCOMING_FEATURE_6_0 = YES`를 켭니다. 동시성 문제는 경고로 나오고 빌드는 통과합니다.
2. 모듈별로 경고를 모두 해결합니다.
3. 마지막에 `SWIFT_VERSION = 6`으로 올립니다.

### 설정은 프로젝트 파일에 넣었습니다

작업 규모를 가늠하려고 `xcodebuild` 명령줄에 동시성 검사 설정을 덮어써 봤는데, Swift 6.4에서는 TCA 빌드가 실패했습니다.

명령줄에서 지정한 설정은 의존성 타깃에도 적용됩니다. 언어 모드 5로 작성된 의존성에 `SWIFT_UPCOMING_FEATURE_6_0`이 켜지면서 컴파일되지 않았습니다.

그래서 프로젝트 설정 파일에서 직접 관리하는 타깃에만 넣었습니다. 외부 의존성의 언어 모드는 그대로 두었습니다. Tuist는 `SWIFT_VERSION`을 타깃마다 넣기 때문에 프로젝트 기본 설정이 아니라 타깃 설정에 넣어야 했습니다.

### 모듈별로 나눠 AI 에이전트에게 맡겼습니다

수정 작업은 AI 에이전트에게 맡겼습니다. [하네스 기록](https://leetaek.github.io/posts/2026-11-10-ai-orchestration-07-harness/)에서 소개한 Task DAG 방식을 썼습니다.

전체 작업을 의존 관계에 따라 태스크 10개로 나눴습니다. 먼저 동시성 검사를 경고로 켜고, 서로 의존하지 않는 모듈은 각각 독립된 Git worktree에서 병렬로 수정했습니다. 모든 모듈의 경고를 해결한 뒤 마지막에 언어 모드를 올렸습니다.

전환 범위와 툴체인, 오류 종류별 해결 방법은 제가 미리 정했습니다.

작업 도중에 직접 판단해야 하는 문제도 하나 있었습니다. iCloud 동기화 상태를 관리하는 클래스에 `@unchecked Sendable`을 붙일지, 클래스 전체를 `@MainActor`로 격리할지였습니다. `@unchecked Sendable`은 새로 쓰지 않기로 정해 두었기 때문에 `@MainActor`를 선택했습니다.

### 격리를 바꾸면 호출부도 함께 고쳐야 했습니다

검사를 경고로 켜 두었으니 작업 중에 빌드가 실패할 일은 없다고 생각했습니다. 그런데 한 타입을 `@MainActor`로 바꾸자 다른 모듈의 빌드가 실패했습니다.

격리되지 않은 동기 함수에서 MainActor 프로퍼티를 읽는 코드는 언어 모드 5에서도 컴파일 오류였습니다. 경고로 켜 둔 설정과는 상관이 없었습니다.

그 뒤로는 타입의 격리 방식을 바꿀 때 그 타입을 쓰는 호출부까지 한 태스크로 묶습니다.

### 결과

- 동시성 경고 355건 → 0건(Xcode 27 기준, UI 테스트 116건 포함)
- iPadOS 17.5 · 18.6 · 26.2 · 27.0 전체 회귀 테스트 실패 0
- 제품 코드의 `@unchecked Sendable` 6개 → 5개(지금은 3개), `nonisolated(unsafe)` 0개

전날 사전 측정에서는 322건이었습니다. 그 뒤 코드가 바뀌어서 실제 작업을 시작한 시점의 355건을 기준으로 삼았습니다. 경고 수는 Claude Code로 빌드 로그를 분석해 집계했습니다.

남은 `@unchecked Sendable` 3개는 `UserDefaults`나 `FileManager`처럼 SDK가 Sendable로 표기하지 않은 타입을 가진 경우입니다.

## 검사를 우회하는 방법과 정해 둔 규칙

동시성 오류는 대개 검사를 우회하는 코드 한 줄로도 사라집니다.

| 우회 방법 | 하는 일 |
|---|---|
| `nonisolated(unsafe)` | 전역 · static 가변 상태 검사를 끕니다 |
| `@unchecked Sendable` | 「이 타입은 안전하다」고 컴파일러에게 약속합니다. 확인은 하지 않습니다 |
| `@preconcurrency import` | 그 모듈 타입의 Sendable 검사를 느슨하게 합니다 |
| `MainActor.assumeIsolated` | 「지금 메인 스레드다」라고 가정합니다. 틀리면 실행 중에 멈춥니다 |

이렇게 컴파일 오류를 없애도 동시성 문제가 실제로 해결됐다는 보장은 없습니다. 그래서 새기다에서는 방법마다 언제 허용할지를 정했습니다.

- `nonisolated(unsafe)`는 쓰지 않습니다.
- `@unchecked Sendable`은 이미 쓰던 파일만 예외로 두고 새로 쓰지 않습니다.
- `@preconcurrency import`는 SDK가 Sendable을 표기하지 않은 경우에만 씁니다.
- `assumeIsolated`는 MainActor에서 도는 것이 보장된 리듀서 본문에서만 씁니다.

`nonisolated(unsafe)`와 `@unchecked Sendable`은 SwiftLint 커스텀 규칙을 추가해, 새로 쓰면 lint 오류가 나게 했습니다.

```yaml
custom_rules:
  ban_unsafe_isolation:
    regex: 'nonisolated\(unsafe\)'
    excluded_match_kinds: [comment, doccomment, string]
    message: 'static let, 잠금으로 감싼 값, @MainActor 중 하나로 고칩니다'
    severity: error
```

## 전환 후 달라진 점

**컴파일러가 확인해 주는 범위가 넓어졌습니다.** 저는 에이전트가 쓴 코드를 전부 읽지 않습니다. 특히 동시성 문제는 코드를 읽어도 놓치기 쉽습니다. 전환한 뒤로는 빌드할 때마다 컴파일러가 같은 기준으로 검사합니다. [무엇을 확인했나](https://leetaek.github.io/posts/2026-11-09-ai-orchestration-06-verification/#swift-64로-전환하고-동시성-검사를-강화했습니다)에서 짧게 언급한 내용을 이 글에서 자세히 적었습니다.

**에이전트가 읽는 예외 목록을 관리합니다.** [자주 어기는 규칙을 린트로 옮긴 것](https://leetaek.github.io/posts/2026-11-10-ai-orchestration-07-harness/#실수를-규칙으로-올리기)처럼 우회도 lint로 막았고, 남은 예외는 어디에 왜 남았고 언제 지울 수 있는지를 문서에 표로 적어 두었습니다. 에이전트는 작업 전에 이 문서를 읽습니다.

**컴파일 오류 때문에 구현 방식을 다시 정하게 됐습니다.** 전환 뒤에 알림 기능을 만들면서 `UNUserNotificationCenterDelegate`의 async 메서드를 `@MainActor`로 두었더니 컴파일 오류가 났습니다. `UNNotificationResponse`가 Sendable이 아니기 때문입니다. 언어 모드 5였다면 이 오류를 보지 못하고 넘어갔을 수 있습니다. 결국 격리하지 않은 completion handler 방식으로 구현했습니다.

**모든 세션이 같은 컴파일러를 씁니다.** 에이전트 세션마다 다른 Xcode로 빌드하면 한 세션이 해결한 경고가 다른 세션에서 다시 나옵니다. 툴체인을 통일한 뒤로는 이런 일이 없습니다.

### 남은 과제

- **Xcode 26.x를 포기했습니다.** 다른 프로젝트 때문에 맥의 기본 Xcode는 바꿀 수 없어서 새기다 명령마다 `DEVELOPER_DIR`로 Xcode 27을 지정합니다.
- **테스트 더블의 `@unchecked Sendable` 17개는 그대로 남았습니다.** 전환 때 경고가 나지 않아 손대지 않았고 예외 목록에만 넣어 두었습니다.
- **단위 테스트만으로 확인하기 어려운 곳이 있습니다.** 사진, 결제, 광고 SDK의 콜백은 단위 테스트만으로 검증하기 어려웠습니다. 그 경로의 격리 방식을 바꿨을 때는 시뮬레이터나 실기기에서 해당 기능을 직접 실행해 확인했습니다.
- **Approachable Concurrency와 기본 MainActor 격리는 이번 전환에서 뺐습니다.** 동작이 바뀌는 설정이라 따로 확인할 계획입니다.

## 자주 만난 오류 다섯 종류

여기부터는 전환하면서 자주 만난 오류와 해결 방법을 종류별로 정리했습니다.

사전 측정(Xcode 26.3, 약 210건)에서 경고의 약 77%가 아래 다섯 종류였습니다.

| 종류 | 건수 |
|---|---|
| 전역 · static 가변 상태 | 61 |
| MainActor 격리 | 47 |
| `@Sendable` 클로저의 캡처 | 24 |
| 경계를 넘는 값(sending) | 20 |
| async 함수 안의 `NSLock` | 10 |

아래 코드는 설명을 위해 새로 쓴 예제입니다. 오류 메시지는 Swift 6.4(Xcode 27.0)에서 언어 모드 6으로 컴파일해 나온 것을 옮겼고, 같은 코드가 언어 모드 5에서 어떻게 되는지도 확인해 함께 적었습니다.

### 1. 전역 · static 가변 상태

**문제.** `static var`는 어디서든 동시에 읽고 쓸 수 있습니다. 언어 모드 5에서는 경고 없이 컴파일됩니다.

```swift
enum ThumbnailCache {
  // error: static property 'entries' is not concurrency-safe
  // because it is nonisolated global shared mutable state
  static var entries: [String: Data] = [:]
}
```

![Xcode 27에서 언어 모드 6으로 빌드하면 static var 한 줄 때문에 빌드가 실패합니다](/images/swift6-language-mode/swift6-language-mode-with-agents-2-static-var-error.jpg)

**해결 방법.** 값이 바뀌지 않으면 `static let`으로 선언합니다. 값을 바꿔야 한다면 `LockIsolated`나 `Mutex`로 공유 상태를 감싸고, 그 프로퍼티를 `let`으로 선언합니다. 무엇으로 감쌀지는 최소 지원 버전에 따라 달라집니다.

**iOS 17 이하를 지원할 때.** 새기다는 최소 지원 버전이 iOS 17이라 swift-concurrency-extras의 `LockIsolated`를 씁니다. TCA의 의존성에 이미 포함된 라이브러리입니다.

```swift
import ConcurrencyExtras

enum ThumbnailCache {
  static let entries = LockIsolated<[String: Data]>([:])
}

// 쓰기
ThumbnailCache.entries.withValue { $0["cover"] = data }
// 읽기
let cached = ThumbnailCache.entries.withValue { $0["cover"] }
```

라이브러리를 추가하고 싶지 않으면 iOS 16부터 쓸 수 있는 `OSAllocatedUnfairLock`도 같은 방식으로 쓸 수 있습니다.

**iOS 18 이상만 지원할 때.** 표준 라이브러리의 `Mutex`를 씁니다. `Synchronization` 모듈에 있어 외부 라이브러리를 추가할 필요가 없습니다.

```swift
import Synchronization

enum ThumbnailCache {
  static let entries = Mutex<[String: Data]>([:])
}

// 쓰기
ThumbnailCache.entries.withLock { $0["cover"] = data }
// 읽기
let cached = ThumbnailCache.entries.withLock { $0["cover"] }
```

사용법은 비슷하지만 `Mutex`에는 두 가지 특징이 있습니다.

- `Mutex`는 복사할 수 없는 타입(`~Copyable`)입니다. 잠금이 실수로 복사돼 서로 다른 잠금으로 같은 상태를 보호하게 되는 일이 컴파일 단계에서 막힙니다.
- 아래 예제처럼 가변 상태를 `Mutex`로 보호하면 `@unchecked` 없이 `Sendable`을 따르는 클래스를 만들 수 있습니다.

```swift
import Synchronization

final class DownloadCounter: Sendable {
  private let count = Mutex(0)

  func increment() { count.withLock { $0 += 1 } }
  var value: Int { count.withLock { $0 } }
}
```

최소 지원 버전이 iOS 17인 타깃에서는 `'Mutex' is only available in iOS 18.0 or newer` 오류가 납니다. 저장 프로퍼티는 `if #available`로 타입을 나눌 수 없어서, 최소 지원 버전을 iOS 18로 올릴 때 한꺼번에 바꿀 계획입니다.

TCA의 `initialState`와 `DependencyKey`의 `liveValue`, `testValue`에서도 같은 오류가 났습니다. `static let`으로 두고 타입을 Sendable로 만들었습니다.

### 2. MainActor 격리

**문제.** `@MainActor` 타입이 격리 표기가 없는 프로토콜을 따르면, 그 프로토콜을 통해 다른 스레드에서 호출될 수 있습니다. 언어 모드 5에서는 경고이고 6에서는 오류입니다.

```swift
protocol ColorProviding {
  func currentColor() -> UIColor
}

@MainActor
// error: conformance of 'PaletteController' to protocol 'ColorProviding'
// crosses into main actor-isolated code and can cause data races
final class PaletteController: ColorProviding {
  var selectedColor: UIColor = .black
  func currentColor() -> UIColor { selectedColor }
}
```

**해결 방법.** Swift 6.2부터는 프로토콜 채택(conformance)에 `@MainActor`를 지정할 수 있습니다. 이렇게 하면 MainActor 밖에서 이 프로토콜을 통해 접근하는 코드가 컴파일 오류가 됩니다.

```swift
extension PaletteController: @MainActor ColorProviding {
  func currentColor() -> UIColor { selectedColor }
}
```

UI 계층 타입은 메서드마다가 아니라 타입 단위로 `@MainActor`를 붙였습니다. XCUITest 클래스도 마찬가지입니다. `XCUIApplication`이 `@MainActor`로 격리돼 있어서 UI 테스트 파일 4개에서만 116건이 나왔는데, 클래스에 `@MainActor`를 붙이는 것으로 해결됐습니다.

MainActor 관련 오류가 모두 Swift 6에서 새로 생기는 것은 아닙니다. 격리되지 않은 동기 함수에서 MainActor 메서드를 호출하는 코드는 언어 모드 5에서도 오류입니다.

```swift
final class PaletteObserver: NSObject {
  let controller: PaletteController   // @MainActor

  @objc func didReceiveReset(_ note: Notification) {
    // 언어 모드 5 · 6 모두 error: call to main actor-isolated instance
    // method 'reset()' in a synchronous nonisolated context
    controller.reset()
  }
}
```

### 3. `@Sendable` 클로저의 캡처

**문제.** TCA의 `.run`처럼 다른 곳에서 실행될 수 있는 클로저가 Sendable이 아닌 값을 캡처합니다. 언어 모드 5에서는 경고 없이 컴파일됩니다.

```swift
final class SaveClient {
  var count = 0
  func save() async { count += 1 }
}

struct SaveReducer {            // SaveClient 가 class 라 Sendable 이 아님
  var client: SaveClient

  func run(_ work: @escaping @Sendable () async -> Void) { ... }

  func save() {
    run {
      // error: capture of 'self' with non-Sendable type
      // 'SaveReducer' in a '@Sendable' closure
      await self.client.save()
    }
  }
}
```

`Task.detached`처럼 `sending` 클로저를 받는 API에 넘기면 메시지가 다릅니다(`passing closure as a 'sending' parameter risks causing data races ...`). 원인은 같습니다.

**해결 방법.** 가능하면 그 타입이 `Sendable`을 따르도록 고칩니다.

```swift
struct SaveClient: Sendable {
  var save: @Sendable () async -> Void
}

struct SaveReducer: Sendable {
  var client: SaveClient
  ...
}
```

리듀서는 대부분 의존성만 갖고 있어서 `Sendable`을 붙이는 것으로 해결됐습니다. Sendable로 만들 수 없는 타입만 클로저의 캡처 목록에 필요한 값을 따로 적었습니다.

### 4. 경계를 넘는 값

**문제.** actor 안에서 만든 Sendable이 아닌 객체를 actor 밖으로 반환합니다. SwiftData의 `@Model` 객체가 대표적입니다. 오류는 선언이 아니라 호출하는 쪽에서 납니다. 언어 모드 5에서는 경고 없이 컴파일됩니다.

```swift
actor DrawingStore {
  func fetchAll() throws -> [Drawing] { ... }   // Drawing 은 @Model
}

func show(store: DrawingStore) async throws {
  // error: non-Sendable '[Drawing]'-typed result can not be returned from
  // actor-isolated instance method 'fetchAll()' to nonisolated context
  let all = try await store.fetchAll()
}
```

**해결 방법.** actor 안에서 Sendable 구조체(DTO)로 바꿔서 넘깁니다. 화면은 `@Model`을 직접 다루지 않습니다.

```swift
struct DrawingSnapshot: Sendable { let id: UUID; let data: Data }

actor DrawingStore {
  func fetchAll() throws -> [DrawingSnapshot] { ... }
}
```

건수에 비해 고칠 코드가 많았습니다. 화면의 State에서 `@Model` 배열을 직접 쓰던 곳을 DTO로 바꿔야 했기 때문입니다.

### 5. async 함수 안의 `NSLock`

**문제.** async 함수 안에서 `lock()`과 `unlock()`을 따로 호출하면, 그 사이에 `await`가 끼어 잠근 스레드와 푸는 스레드가 달라질 수 있습니다. 언어 모드 5에서는 경고이고 6에서는 오류입니다.

```swift
func increment() async {
  // error: instance method 'lock' is unavailable from asynchronous
  // contexts; Use async-safe scoped locking instead
  lock.lock()
  value += 1
  lock.unlock()
}
```

**해결 방법.** `withLock { }`으로 바꿉니다.

```swift
func increment() async {
  lock.withLock { value += 1 }
}
```

새 코드에는 `NSLock`과 `var` 조합 대신 1번의 `LockIsolated`(iOS 18 이상이면 `Mutex`)를 씁니다.

## 마치며

이번 전환에서 가장 중요했던 결정은 언어 모드를 올리는 시점이었습니다. 처음부터 올렸다면 오류를 고칠 때마다 다시 빌드해 다음 오류를 확인해야 했습니다. 언어 모드 5에서 경고로 먼저 확인했기 때문에 전체 작업 규모를 파악하고 모듈별로 나눠 병렬로 진행할 수 있었습니다.

컴파일러가 에이전트의 실수를 몇 번 잡았는지는 세어 보지 않아서, 동시성 결함이 실제로 얼마나 줄었는지는 아직 알 수 없습니다. 다만 앞으로 작성하는 코드에는 이전보다 엄격한 검사가 적용됩니다.

다음 버전에서는 제품 코드와 테스트 더블에 남아 있는 `@unchecked Sendable`을 줄여 볼 계획입니다.

## 참고

- [Swift 6 마이그레이션 가이드](https://www.swift.org/migration/documentation/migrationguide/)
- [SE-0423: Dynamic actor isolation enforcement from non-strict-concurrency contexts](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0423-dynamic-actor-isolation.md)
- [SwiftLint custom rules](https://realm.github.io/SwiftLint/custom_rules.html)

이 글은 작업 기록을 바탕으로 AI 도움을 받아 정리했습니다.
