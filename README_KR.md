# Go-advice

(일부 조언은 [go-critic](https://github.com/go-critic/go-critic)에 구현되어 있습니다)

- [中文版](./README_ZH.md)
- [한국어](./README_KR.md)

## 목차

- [Go Proverbs](#go-proverbs)
- [The Zen of Go](#the-zen-of-go)
- [Code](#code)
- [Concurrency](#concurrency)
- [Performance](#performance)
- [Modules](#modules)
- [Build](#build)
- [Testing](#testing)
- [Tools](#tools)
- [Misc](#misc)

### Go Proverbs

- 메모리를 공유하여 통신하지 말고, 통신하여 메모리를 공유하라.
- 동시성(concurrency)은 병렬 처리(parallelism)가 아니다.
- 채널은 조율(orchestrate)하고, 뮤텍스는 직렬화(serialize)한다.
- 인터페이스가 커질수록 추상화는 약해진다.
- 제로값(zero value)을 유용하게 만들어라.
- `interface{}`는 아무 말도 하지 않는다.
- `gofmt`의 스타일은 누구의 취향도 아니지만, `gofmt`는 모두가 좋아하는 스타일이다.
- 약간의 복사가 약간의 의존성보다 낫다.
- Syscall은 항상 build tags로 보호(guard)되어야 한다.
- Cgo는 항상 build tags로 보호(guard)되어야 한다.
- Cgo는 Go가 아니다.
- `unsafe` 패키지에는 어떠한 보장(guarantee)도 없다.
- 명료함(clear)이 영리함(clever)보다 낫다.
- 리플렉션(reflection)은 결코 명료하지 않다.
- 에러는 값이다.
- 에러를 검사하는 데 그치지 말고, 우아하게 처리하라.
- 아키텍처를 설계하고, 컴포넌트에 이름을 붙이고, 세부사항을 문서화하라.
- 문서는 사용자를 위한 것이다.
- 패닉하지 마라.

저자: Rob Pike
더 보기: https://go-proverbs.github.io/

### The Zen of Go

- 각 패키지는 단일 목적을 수행한다.
- 에러를 명시적으로 처리하라.
- 깊이 중첩하지 말고 일찍 반환(return early)하라.
- 호출자(caller)에게 동시성(concurrency)을 맡겨라.
- 고루틴을 시작하기 전에, 언제 멈춰야 할지 알아라.
- 패키지 레벨 상태를 피하라.
- 단순함이 중요하다.
- 패키지 API의 동작을 고정하기 위해 테스트를 작성하라.
- 느리다고 생각되면, 먼저 벤치마크로 증명하라.
- 절제는 미덕이다.
- 유지보수성을 고려하라.

저자: Dave Cheney
더 보기: https://the-zen-of-go.netlify.app/

### Code

#### 항상 `go fmt`를 실행하라.

커뮤니티는 공식 Go 포맷을 사용한다. 새로운 바퀴를 재발명하지 말자.

코드의 엔트로피를 줄이기 위해 노력하라. 이는 코드를 읽기 쉽게 만들어 모두에게 도움이 된다.

#### 여러 if-else 구문은 switch로 합칠 수 있다

```go
// 나쁘지 않음 (NOT BAD)
if foo() {
	// ...
} else if bar == baz {
	// ...
} else {
	// ...
}

// 더 나은 방법 (BETTER)
switch {
case foo():
	// ...
case bar == baz:
	// ...
default:
	// ...
}
```

#### 신호 전달에는 `chan bool` 대신 `chan struct{}`를 사용하라.

구조체 내에서 `chan bool`을 정의하면, 이 값이 어떻게 사용될지 이해하기 어려울 수 있다. 예:

```go
type Service struct {
	deleteCh chan bool // 이 bool이 의미하는 것은?
}
```

`chan struct{}`로 변경하면 더 명확해진다. 값에는 관심이 없고(`struct{}`는 항상 동일), 오직 이벤트 발생 여부에만 관심이 있음을 명시적으로 표현할 수 있다. 예:

```go
type Service struct {
	deleteCh chan struct{} // 이벤트 발생 시 삭제.
}
```

#### `time.Duration(30) * time.Second` 대신 `30 * time.Second`를 사용하라.

타입이 지정되지 않은 상수(untyped const)를 굳이 타입으로 감쌀 필요가 없다. 컴파일러가 알아서 처리한다. 또한 상수를 앞에 배치하는 것을 권장한다:

```go
// 나쁨 (BAD)
delay := time.Second * 60 * 24 * 60

// 매우 나쁨 (VERY BAD)
delay := 60 * time.Second * 60 * 24

// 좋음 (GOOD)
delay := 24 * 60 * 60 * time.Second

// 더 좋음 (EVEN BETTER)
delay := 24 * time.Hour
```

#### `int64` + 변수명 대신 `time.Duration`을 사용하라

```go
// 나쁨 (BAD)
var delayMillis int64 = 15000

// 좋음 (GOOD)
var delay time.Duration = 15 * time.Second
```

#### `const`는 타입별로, `var`는 로직 및/또는 타입별로 묶어라

```go
// 나쁨 (BAD)
const (
	foo     = 1
	bar     = 2
	message = "warn message"
)

// 대체로 나쁨 (MOSTLY BAD)
const foo = 1
const bar = 2
const message = "warn message"

// 좋음 (GOOD)
const (
	foo = 1
	bar = 2
)

const message = "warn message"
```

이 패턴은 `var`에도 동일하게 적용된다.

- [ ] 블로킹 또는 I/O 함수 호출은 취소 가능하거나 최소한 타임아웃이 가능해야 한다.
- [ ] 정수 상수 값에 대해 `Stringer` 인터페이스를 구현하라.
  - https://pkg.go.dev/golang.org/x/tools/cmd/stringer
- [ ] `defer`의 에러를 확인하라.

```go
defer func() {
	err := ocp.Close()
	if err != nil {
		rerr = err
	}
}()
```

- [ ] 패닉하거나 `os.Exit`를 수행하는 `checkErr` 함수를 사용하지 말 것.
- [ ] 아주 특정한 상황에서만 패닉을 사용하라. 에러는 반드시 처리해야 한다.
- [ ] enum에 alias를 사용하지 말 것. 타입 안전성(type safety)이 깨진다.
  - https://play.golang.org/p/MGbeDwtXN3

```go
package main

type Status = int
type Format = int // `=`를 제거하면 타입 안전성이 생긴다

const A Status = 1
const B Format = 1

func main() {
	println(A == B)
}
```

- [ ] 반환 파라미터를 생략할 경우 명시적으로 표현하라.
  - `f()` 대신 `_ = f()`를 사용할 것.
- [ ] 슬라이스 초기화 단축 표현은 `a := []T{}`이다.
- [ ] 배열이나 슬라이스를 순회할 때 range 루프를 사용하라.
  - `for i := 3; i < 7; i++ {...}` 대신 `for _, c := range a[3:7] {...}`을 사용할 것.
- [ ] 여러 줄 문자열에는 백쿼트(`` ` ``)를 사용하라.
- [ ] 사용하지 않는 파라미터는 `_`로 무시하라.

```go
func f(a int, _ string) {}
```

- [ ] 타임스탬프를 비교할 때는 `time.Before` 또는 `time.After`를 사용하라. `time.Sub`으로 duration을 구한 뒤 그 값을 비교하지 말 것.
- [ ] `context`는 항상 `ctx`라는 이름으로 함수의 첫 번째 파라미터로 전달하라.
- [ ] 같은 타입의 파라미터 여러 개는 짧게 선언할 수 있다.

```go
func f(a int, b int, s string, p string)
```

```go
func f(a, b int, s, p string)
```

- [ ] 슬라이스의 제로값은 `nil`이다.
  - https://play.golang.org/p/pNT0d_Bunq

```go
var s []int
fmt.Println(s, len(s), cap(s))
if s == nil {
	fmt.Println("nil!")
}
// Output:
// [] 0 0
// nil!
```

  - https://play.golang.org/p/meTInNyxtk

```go
var a []string
b := []string{}

fmt.Println(reflect.DeepEqual(a, []string{}))
fmt.Println(reflect.DeepEqual(b, []string{}))
// Output:
// false
// true
```

- [ ] enum 타입을 `<`, `>`, `<=`, `>=`로 비교하지 말 것.
  - 명시적인 값을 사용하라. 아래와 같이 하지 말 것:

```go
value := reflect.ValueOf(object)
kind := value.Kind()
if kind >= reflect.Chan && kind <= reflect.Slice {
	// ...
}
```

- [ ] 데이터를 상세하게 출력하려면 `%+v`를 사용하라.
- [ ] 빈 구조체 `struct{}`를 주의하라. 관련 이슈: https://github.com/golang/go/issues/23440
  - 더 보기: https://play.golang.org/p/9C0puRUstrP

```go
func f1() {
	var a, b struct{}
	print(&a, "\n", &b, "\n") // 같은 주소를 출력
	fmt.Println(&a == &b)     // 비교 결과는 false
}

func f2() {
	var a, b struct{}
	fmt.Printf("%p\n%p\n", &a, &b) // 역시 같은 주소
	fmt.Println(&a == &b)          // ...그러나 비교 결과는 true
}
```

- [ ] `fmt.Errorf`로 에러를 래핑하라.
  - 예: `fmt.Errorf("추가 메시지: %w", err)`
- [ ] Go의 `range`를 주의하라:
  - `for i := range a`와 `for i, v := range &a`는 `a`의 복사본을 만들지 않는다.
  - 그러나 `for i, v := range a`는 `a`의 복사본을 만든다.
  - 더 보기: https://play.golang.org/p/4b181zkB1O
- [ ] 존재하지 않는 키를 맵에서 읽어도 패닉이 발생하지 않는다.
  - `value := map["no_key"]`는 제로값이 된다.
  - `value, ok := map["no_key"]`가 훨씬 낫다.
- [ ] 파일 작업에 raw 파라미터를 사용하지 말 것.
  - `os.MkdirAll(root, 0700)`과 같은 8진수 파라미터 대신
  - `os.FileMode`와 같이 미리 정의된 상수 타입을 사용하라.
- [ ] `iota`에는 반드시 타입을 지정하라.
  - https://play.golang.org/p/mZZdMaI92cI

```go
const (
	_ = iota
	testvar // int 타입
)
```

vs

```go
type myType int
const (
	_ myType = iota
	testvar // myType 타입
)
```

#### 소유하지 않은 구조체에 `encoding/gob`을 사용하지 마라.

어느 시점에서 구조체가 변경될 수 있고, 이를 놓칠 수 있다. 결과적으로 찾기 어려운 버그가 발생할 수 있다.

#### 특히 return 구문에서 평가 순서에 의존하지 마라.

```go
// 나쁨 (BAD)
return res, json.Unmarshal(b, &res)

// 좋음 (GOOD)
err := json.Unmarshal(b, &res)
return res, err
```

#### 키 없는 리터럴(unkeyed literal)을 방지하려면 `_ struct{}` 필드를 추가하라:

```go
type Point struct {
	X, Y float64
	_    struct{} // 키 없는 리터럴 방지
}
```

`Point{X: 1, Y: 1}`은 정상이지만, `Point{1, 1}`은 컴파일 에러가 발생한다:

```
./file.go:1:11: too few values in Point literal
```

`go vet`에서도 이를 검사한다.

#### 구조체 비교를 방지하려면 `func` 타입의 빈 필드를 추가하라.

```go
type Point struct {
	_ [0]func()	// 비공개(unexported), 크기가 0인 비교 불가 필드
	X, Y float64
}
```

#### `http.Handler` 대신 `http.HandlerFunc`를 사용하라.

`http.HandlerFunc`는 함수 하나만 있으면 되지만, `http.Handler`는 타입이 필요하다.

#### `defer`는 함수 상단으로 올려라.

코드 가독성이 향상되고, 함수 종료 시 어떤 동작이 실행되는지 명확하게 파악할 수 있다.

#### JavaScript는 정수를 부동소수점으로 파싱하므로 int64가 오버플로우될 수 있다.

`json:"id,string"`을 사용하라.

```go
type Request struct {
	ID int64 `json:"id,string"`
}
```

### Concurrency

- [ ] 스레드 안전한 방식으로 한 번만 실행해야 할 작업에는 `sync.Once`가 최선이다.
  - 플래그, 뮤텍스, 채널, 아토믹을 사용하지 말 것.
- [ ] 영원히 블로킹하려면 `select{}`를 사용하라. 채널 없이 신호를 기다린다.
- [ ] 채널 내부에서 close하지 말 것. 닫는 것은 채널 생성자의 책임이다.
  - 닫힌 채널에 쓰면 패닉이 발생한다.
- [ ] `math/rand`의 `func NewSource(seed int64) Source`는 동시성-안전(concurrency-safe)하지 않다. 기본 `lockedSource`는 동시성-안전하다. 이슈 참고: https://github.com/golang/go/issues/3611
  - 더 보기: https://pkg.go.dev/math/rand
- [ ] 커스텀 타입의 아토믹 값이 필요하다면 [atomic.Value](https://pkg.go.dev/sync/atomic#Value)를 사용하라.

### Performance

- [ ] `defer`를 생략하지 마라.
  - 대부분의 경우 200ns 성능 향상은 무시해도 좋다.
- [ ] 항상 HTTP body를 닫아라: `defer r.Body.Close()`
  - 고루틴 누수가 필요한 경우가 아니라면.
- [ ] 메모리 할당 없이 필터링하기.

```go
b := a[:0]
for _, x := range a {
	if f(x) {
		b = append(b, x)
	}
}
```

#### 컴파일러의 경계 검사(bound check) 제거를 돕는 패턴: `_ = b[7]`

- [ ] `time.Time`은 포인터 필드인 `time.Location`을 가지며, 이는 Go GC에 부담이 된다.
  - `time.Time`을 대량으로 사용할 때만 해당되며, 그 외에는 타임스탬프를 사용하라.
- [ ] `regexp.Compile` 대신 `regexp.MustCompile`을 사용하라.
  - 대부분의 경우 정규표현식은 변경되지 않으므로 `func init`에서 초기화하라.
- [ ] 핫 패스(hot path)에서 `fmt.Sprintf`를 과도하게 사용하지 마라. 버퍼 풀 관리와 인터페이스의 동적 디스패치로 인해 비용이 크다.
  - `fmt.Sprintf("%s%s", var1, var2)`는 단순한 문자열 연결을 고려하라.
  - `fmt.Sprintf("%x", var)`는 `hex.EncodeToString` 또는 `strconv.FormatInt(var, 16)` 사용을 고려하라.
- [ ] body를 사용하지 않는다면 항상 버려라: `io.Copy(io.Discard, resp.Body)`
  - body를 끝까지 읽고 닫지 않으면 HTTP 클라이언트의 Transport가 커넥션을 재사용하지 않는다.

```go
res, _ := client.Do(req)
io.Copy(io.Discard, res.Body)
defer res.Body.Close()
```

- [ ] 루프 안에서 `defer`를 사용하지 마라. 그렇지 않으면 메모리 누수가 발생할 수 있다.
  - defer는 불필요하게 스택을 계속 증가시키기 때문이다.
- [ ] 채널 누수가 필요하지 않다면 ticker를 반드시 중지하라.

```go
ticker := time.NewTicker(1 * time.Second)
defer ticker.Stop()
```

- [ ] 커스텀 마샬러(custom marshaler)로 마샬링 속도를 높여라.
  - 단, 사용 전에 반드시 프로파일링하라! 예: https://play.golang.org/p/SEm9Hvsi0r

```go
func (entry Entry) MarshalJSON() ([]byte, error) {
	buffer := bytes.NewBufferString("{")
	first := true
	for key, value := range entry {
		jsonValue, err := json.Marshal(value)
		if err != nil {
			return nil, err
		}
		if !first {
			buffer.WriteString(",")
		}
		first = false
		buffer.WriteString(key + ":" + string(jsonValue))
	}
	buffer.WriteString("}")
	return buffer.Bytes(), nil
}
```

- [ ] `sync.Map`은 만능이 아니다. 충분한 이유 없이 사용하지 마라.
  - 참고: https://github.com/golang/go/blob/master/src/sync/map.go#L12
- [ ] non-pointer 값을 `sync.Pool`에 저장하면 메모리가 할당된다.
  - 참고: https://staticcheck.io/docs/checks/SA6002

- [ ] 탈출 분석(escape analysis)에서 포인터를 숨기려면 다음 함수를 신중하게(!!!) 사용할 수 있다:
  - 출처: https://go-review.googlesource.com/c/go/+/86976

```go
// noescape hides a pointer from escape analysis.  noescape is
// the identity function but escape analysis doesn't think the
// output depends on the input. noescape is inlined and currently
// compiles down to zero instructions.
func noescape(p unsafe.Pointer) unsafe.Pointer {
	x := uintptr(p)
	return unsafe.Pointer(x ^ 0)
}
```

- [ ] 가장 빠른 atomic swap을 원한다면:
  `m := (*map[int]int)(atomic.LoadPointer(&ptr))`
- [ ] 순차적 읽기/쓰기가 많은 경우 buffered I/O를 사용하라.
  - 시스템 콜 횟수를 줄이기 위해서.
- [ ] 맵을 비우는 2가지 방법이 있다:
  - 맵 메모리 재사용

```go
for k := range m {
	delete(m, k)
}
```

  - 새로 할당

```go
m = make(map[int]int)
```

### Modules

- [ ] CI에서 `go.mod`(및 `go.sum`)가 최신 상태인지 테스트하려면:
  https://blog.urth.org/2019/08/13/testing-go-mod-tidiness-in-ci/

### Build

- [ ] 다음 명령으로 바이너리를 경량화하라: `go build -ldflags="-s -w" ...`
- [ ] 테스트를 빌드별로 분리하는 쉬운 방법:
  - `// +build integration`을 사용하고 `go test -v --tags integration .`으로 실행하라.
- [ ] 가장 작은 Go Docker 이미지:
  - https://twitter.com/bbrodriges/status/873414658178396160
  - `CGO_ENABLED=0 go build -ldflags="-s -w" app.go && tar C app | docker import - myimage:latest`
- [ ] CI에서 `go fmt`를 실행하고 diff를 비교하라.
  - 모든 코드가 생성되고 커밋되었는지 확인할 수 있다.
- [ ] 코드 포맷 오류를 확인하라: `diff -u <(echo -n) <(gofmt -d .)`

### Testing

- [ ] 테스트 파일에서 `package` 대신 `package_test`를 사용하라.
- [ ] `go test -short`를 사용하면 실행할 테스트 수를 줄일 수 있다.

```go
func TestSomething(t *testing.T) {
	if testing.Short() {
		t.Skip("skipping test in short mode.")
	}
}
```

- [ ] 아키텍처에 따라 테스트를 건너뛰어라.

```go
if runtime.GOARM == "arm" {
	t.Skip("this doesn't work under ARM")
}
```

- [ ] `testing.AllocsPerRun`으로 메모리 할당을 추적하라.
  - https://pkg.go.dev/testing#AllocsPerRun
- [ ] 노이즈를 제거하기 위해 벤치마크를 여러 번 실행하라.
  - `go test -test.bench=. -count=20`

### Tools

- [ ] 빠른 치환: `gofmt -w -l -r "panic(err) -> log.Error(err)" .`
- [ ] `go list`로 직접 및 전이적(transitive) 의존성을 모두 조회할 수 있다.
  - `go list -f '{{ .Imports }}' package`
  - `go list -f '{{ .Deps }}' package`
- [ ] 빠른 벤치마크 비교를 위해 `benchstat` 도구를 사용하라.
  - https://pkg.go.dev/golang.org/x/perf/cmd/benchstat
- [ ] [go-critic](https://github.com/go-critic/go-critic) 린터는 이 문서의 여러 조언을 적용한다.
- [ ] `go mod why -m <module>`로 특정 모듈이 `go.mod`에 포함된 이유를 확인할 수 있다.
- [ ] `GOGC=off go build ...`를 사용하면 빌드 속도를 높일 수 있다. [출처](https://twitter.com/mvdan_/status/1107579946501853191)
- [ ] 메모리 프로파일러는 512KB마다 할당 하나를 기록한다. `GODEBUG` 환경변수로 이 비율을 높이면 프로파일에서 더 많은 세부 정보를 볼 수 있다.
  - by https://twitter.com/bboreham/status/1105036740253937664

### Misc

- [ ] 고루틴 덤프하기: https://stackoverflow.com/a/27398062/433041

```go
go func() {
	sigs := make(chan os.Signal, 1)
	signal.Notify(sigs, syscall.SIGQUIT)
	buf := make([]byte, 1<<20)
	for {
		<-sigs
		stacklen := runtime.Stack(buf, true)
		log.Printf("=== received SIGQUIT ===\n*** goroutine dump...\n%s\n*** end\n", buf[:stacklen])
	}
}()
```

- [ ] 컴파일 시점에 인터페이스 구현 여부를 확인하라.

```go
var _ io.Reader = (*MyFastReader)(nil)
```

- [ ] `len`의 인자가 `nil`이면 0을 반환한다.
  - https://pkg.go.dev/builtin#len
- [ ] 익명 구조체는 유용하다.

```go
var hits struct {
	sync.Mutex
	n int
}
hits.Lock()
hits.n++
hits.Unlock()
```

- [ ] `httputil.DumpRequest`는 매우 유용하다. 직접 구현하지 마라.
  - https://pkg.go.dev/net/http/httputil#DumpRequest
- [ ] 콜 스택을 얻으려면 `runtime.Caller`를 사용하라. https://pkg.go.dev/runtime#Caller
- [ ] 임의의 JSON을 마샬링하려면 `map[string]interface{}{}`로 마샬링할 수 있다.
- [ ] `CDPATH`를 설정하면 어디서든 `cd github.com/golang/go`가 가능하다.
  - `bashrc`(또는 이에 상응하는 파일)에 다음 줄을 추가하라: `export CDPATH=$CDPATH:$GOPATH/src`
- [ ] 슬라이스에서 임의 요소 하나를 간단히 뽑는 방법:
  - `[]string{"one", "two", "three"}[rand.Intn(3)]`
