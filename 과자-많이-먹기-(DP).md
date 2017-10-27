# 과자 많이 먹기

과자를 좋아하는 동우는 책상 위에 일렬로 놓아진 과자를 발견하였습니다. 과자에는 맛을 숫자로 평가한 종이가 붙어 있습니다. 동우는 맨 왼쪽부터 순서대로 과자를 먹기로 하였습니다. 동우는 먹을 과자를 고를 때 이전에 먹은 과자보다 맛이 더 좋은 과자만 먹습니다.

제일 처음에 맛이 3인 과자를 먹었다면, 다음에는 4보다 작은 맛의 과자는 먹지 않습니다.

책상위에 놓인 과자의 맛이 입력되면, 동우가 최대 과자를 몇 개를 먹을 수 있는지 반환해주는 eatCookie 함수를 완성하세요.

예를 들어 [1, 4, 2, 6, 3, 4, 1, 5] 가 입력된다면 동우는 1, 3, 5, 6, 8번째 과자(각각의 맛은 1, 2, 3, 4, 5)를 골라 총 5개를 먹을 수 있고, 5개보다 더 많이 먹을 수 있는 방법은 없으므로 5를 리턴하면 됩니다.

## 풀이 코드
``` Swift
func eatCookie(cookies:[Int]) -> Int {
    var eatCountMax = Array(repeating: 0, count: cookies.count)
    eatCountMax[0] = 1
    
    for current in 1...cookies.count-1 {
        var max = 0
        for previous in 0...current-1 {
            if cookies[previous] < cookies[current] && max < eatCountMax[previous] {
                max = eatCountMax[previous]
            }
        }
        eatCountMax[current] = max + 1
    }
    return eatCountMax.max()!
}
```

##  과정 출력

[0, 0, 0, 0, 0, 0, 0, 0]

[1, 0, 0, 0, 0, 0, 0, 0]

[1, 2, 0, 0, 0, 0, 0, 0]

[1, 2, 2, 0, 0, 0, 0, 0]

[1, 2, 2, 3, 0, 0, 0, 0]

[1, 2, 2, 3, 3, 0, 0, 0]

[1, 2, 2, 3, 3, 4, 0, 0]

[1, 2, 2, 3, 3, 4, 1, 0]

[1, 2, 2, 3, 3, 4, 1, 5]


## 해설

![](https://raw.githubusercontent.com/baecheese/Algorism/master/*%20image%20resource/%5BDP%5D%20%EA%B3%BC%EC%9E%90%20%EB%A7%8E%EC%9D%B4%20%EB%A8%B9%EA%B8%B0.png)

* 한 칸씩 가면서 *이전에 것들 중에 current보다 작은 것들 중 가장 큰 값* + 1 (current 포함)
* 반드시 맨 처음은 가장 왼쪽부터 시작한다는 전제가 있었다.