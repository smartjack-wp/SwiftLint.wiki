
# Swift Lint For SmartJack

SwiftLint를 관리하여 iOS 팀 내의 Coding Convention을 확립하기 위함이며,

통일된 코드 구조는 직관적인 코드 이해와 협업 및 유지 보수에 유리하다.

해당 문서는 각 규칙이 적용되어있는 이유를 명시한다.
<br/><br/>

## Explicit Exeptions
코드 내부에서 예외적으로 규칙을 enable/disable 시켜야 하는 경우에는 다음 주석을 이용하며, 아래 예시를 참고한다.<br/>
**// swiftlint[:enable||:disable] [:previous||:this||:next] [<rule>||[<rule1> <rule2> ...]]**
<br/><br/>

소스 파일에서 아래 형식의 주석을 사용하면 룰을 비활성화 할 수 있다.

`// swiftlint:disable <룰1> [<룰2> <룰3>...]`

비활성화된 룰은 해당 파일의 마지막까지 적용되거나, 활성화 주석이 나타날 때까지 적용된다.

`// swiftlint:enable <룰1> [<룰2> <룰3>...]`

예를 들면 다음과 같다.

```swift
// swiftlint:disable colon
let noWarning :String = "" // 변수명 바로 뒤에 콜론이 위치하지 않는다고 경고가 뜨지 않는다.
// swiftlint:enable colon
let hasWarning :String = "" // 변수명 바로 뒤에 콜론이 위치해야 한다는 경고가 표시된다.
```

`disable`과 `enable` 명령 뒤에 `:previous`, `:this`, `:next`를 붙이면 각각 명령이 위치한 **이전 라인**, **현재 라인**, **다음 라인**만 룰이 적용되게 할 수 있다.

예를 들면 다음과 같다.

```swift
// swiftlint:disable:next force_cast
let noWarning = NSNumber() as! Int
let hasWarning = NSNumber() as! Int
let noWarning2 = NSNumber() as! Int // swiftlint:disable:this force_cast
let noWarning3 = NSNumber() as! Int
// swiftlint:disable:previous force_cast
```
그래도 잘 이해가 되지 않는다면 자세한 설명은 [document원본](https://github.com/realm/SwiftLint/blob/master/README_KR.md#코드에서-룰-비활성화하기)의 **코드에서 룰 비활성하기**를 참고하기 바란다.
<br/><br/>

## opt_in_rules:

- enabled_rules → opt_in_rules 변경
- attributes
    - @ attribute들이 일정한 위치에 위치하도록 하기 위함.
- force_unwrapping
    - force unwrapping을 방지하기 위함.
- unused_declaration
    - 사용하지 않는 declaration을 정리하기 위함.
- unused_import
    - 사용하지 않는 import를 정리하기 위함.
<br/><br/>

## disabled_rules:

- force_cast
    - dequeReusable에서 Force Cast 예외적으로 사용하기 위함
- no_fallthrough_only
    - fallthrough만 사용하는 switch case 존재하므로 사용하지 않는다
- private_over_fileprivate
    - 특정 파일에서만 사용하는 component의 경우에는 fileprivate를 사용하기 때문에 사용하지 않는다.
<br/><br/>

## Customized Rules
- line_length : 라인의 글자 수 제한 (Default: warning: 120, error: 200)
    - ignores_function_declarations: **true**<br/>
        → 함수 정의에 대해 lineLength를 적용하지 않음.
    - ignores_comments: **true**<br/>
        → comment에 대해 lineLength를 적용하지 않음.
    - ignores_urls: **true**<br/>
        → url에 대해 lineLength를 적용하지 않음.
    - warning: 130
    - error: 200
<br/>

- function_body_length: 함수 길이 제한(Default: warning: 40, error: 100)<br/>
    → 함수의 길이가 길어져 내용을 한번에 이해 하기 어려운 상황을 막기 위해 사용한다.
    - warning: 50
    - error: 100
<br/>

- function_parameter_count: 함수의 매개변수 제한(Default: warning: 5, error: 8)<br/>
    → 무분별한 매개변수 전달로 인해 함수의 복잡도를 증가시키는 상황을을 막기 위해 사용한다.
    - warning: 5
    - error: 8
<br/>

- file_length: 파일의 길이 제한(Default: warning: 400, error: 1000)<br/>
    → 파일이 무분별하게 길어지는것을 막기 위해 사용한다.
    - ignore_comment_only_lines: **true**
        → comment는 file length에서 제외한다.
    - warning: 1000
    - error: 1500
<br/>

- type_body_length: 타입 길이 제한(Default: warning: 200, error: 350)<br/>
    → 타입의 정의가 무분별하게 길어지는것을 막기 위해 사용한다.<br/>
       프로젝트의 특성 상 class의 길이가 길어지는 경우가 많으므로 configuration을 여유롭게 설정.
    - warning: 500
    - error: 650
<br/>

- identifier_name : 변수명 등 id naming에 대한 제한(Default: min_length w/e: 3/2, max_length w/e: 40/60)<br/>
    → namming convention을 위해 사용한다.
    - allowed_symbols: "_"<br/>
        → 스네이크 케이스를 사용하기 위해 해당 문자 무시.
    - min_length: 2 <br/>
        → 최소 2글자 제한.
<br/>

- cyclomatic_complexity: 코드의 복잡도 제한(Default: warning: 10, error: 20 )<br/>
    → 코드가 복잡해져 이해하기 어려운 상황을 방지하기 위해 사용한다. control flow의 분기를 줄여 복잡도를 낮출 수 있다.
    - warning: 15
    - error: 25
<br/>

- trailing_whitespace: 불필요한 whitespace 제한
    - ignores_empty_lines: **true**<br/>
        → lineSpace를 불필요한 whitespace로 인식하지 않도록 추가.
    - ignores_comments: **true**<br/>
        → comment의 whitespace를 인식하지 않도록 추가.
<br/>