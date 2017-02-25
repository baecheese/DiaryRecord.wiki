유저는 하루에 컨텐츠를 여러 개 쓸 수 있다. 데이터를 효율적으로 가져오기 위해선 필요한 날의 데이터만 가져오는 것이 좋다. 일정 날짜의 timestamp 범위를 알고 데이터를 가져오는 것이다.

아래는 이를 위해 만든 기본 기능이다. 이 메소드를 통해 timestamp의 어디부터 어디까지가 하루인지 알 수 있다.

### 🐬 해당 날짜의 시작 Timestamp 값 구하기

```swift
    func dayStartTimeInterval() -> TimeInterval {
        let dateFormatter = DateFormatter()
        dateFormatter.dateFormat = "yyyy:MM:dd"
        dateFormatter.locale = NSLocale.current
        let dateString = dateFormatter.string(from: Date(timeIntervalSince1970: self))
        let dayStartDate = dateFormatter.date(from: dateString)
        return (dayStartDate?.timeIntervalSince1970)!
    }

```

1. "yyyy:MM:dd" 구조의 dateFormatter 만듬

2. self의 Date를 "yyyy:MM:dd" 구조로 만든 `dateFormatter.string(from: Date)`를 통해 string으로 만든다.
  * self로 사용된 timestamp에 해당하는 년/월/일 만 string으로 나오는 것
  * 시간이 제외된 해당 날짜 만을 구할 수 있다.

3. 2를 통해 구한 날짜를 `dateFomatter.date(from: String)`를 통해 해당 날짜가 시작하는 date를 생성
  * 🌟 시간 정보 없이 날짜만 넣었으니 시작점이 나올 것

4. 생성된 date를 `.timeIntervalSince1970`를 통해 timestamp로 변경


### 🐬 해당 날짜의 종료 Timestamp 값 구하기

```swift
    func dayEndTimeInterval() -> TimeInterval {
        let tomorrow = self.plusDay(dayAmount: 1)
        return tomorrow.dayStartTimeInterval().minusSecond(secondAmount: 1)
    }

    func plusDay(dayAmount:Int) -> TimeInterval {
        let plusSecondsAmount = (TimeInterval)((60 * 60 * 24) * dayAmount)
        return self + plusSecondsAmount
    }
```

1. 원하는 날짜만큼 더해줄 plusDay를 만든다.
  - self에 하루 만큼의 초를 더해준다. (1분: 60초 / 1시간: 60분 / 하루: 24시간)

2. plusDay를 통해 self에 하루를 더한다.

3. 2에서 구한 self + 1일을 `dayStartTimeInterval()`을 통해 시작 timestamp를 구한다.
  - self 다음날의 시작 Timestamp 구해짐

4. `.minusSecond(secondAmount: 1)`로 3에서 구한 값의 1초를 뺀다
  - cf) 해당 앱에서는 23:59:59를 하루의 끝으로 지정.
