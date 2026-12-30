# 1일차 학습: 배열로 개수 세기와 시간 복잡도

문제는 풀지 않고 이 문서만 봅니다. 다음 날 풀 첫 문제는 최빈값 구하기입니다.

## 개념 (20분)

시간 복잡도는 입력 크기 n이 커질 때 연산 횟수가 얼마나 늘어나는지를 나타냅니다. 배열을 한 번 훑으면 O(n), 원소마다 배열 전체를 다시 훑으면 O(n²)입니다. n이 100,000이면 O(n²)은 약 100억 번입니다. 그래서 문제를 읽을 때 입력의 최대 크기를 먼저 확인합니다.

값의 범위가 작고 음수가 없으면, 값을 배열의 인덱스로 써서 개수를 셀 수 있습니다. 값이 0 이상 9 이하이면 크기 10인 배열이 필요합니다. 최댓값이 M이면 배열 크기는 M + 1입니다.

## 실행 방법

예제마다 전체 코드를 `Main.java`에 붙여 넣고 실행합니다. 첫 줄에 숫자의 개수를, 둘째 줄에 숫자들을 공백으로 구분해 입력합니다. `Scanner`의 `nextInt()`는 공백과 줄바꿈을 건너뛰고 다음 정수를 읽습니다.

프로그래머스에서는 입력이 `solution` 메서드의 매개변수로 들어오므로 `Scanner`를 쓰지 않습니다.

## 예제 1. 숫자별 개수 세기 (10분)

0 이상 9 이하인 정수 배열에서 숫자마다 몇 번 나왔는지 구합니다.

```java
import java.util.Arrays;
import java.util.Scanner;

public class Main {
    static int[] countDigits(int[] numbers) {
        int[] count = new int[10];
        for (int n : numbers) {
            count[n]++;
        }
        return count;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] numbers = new int[n];
        for (int i = 0; i < n; i++) {
            numbers[i] = sc.nextInt();
        }
        System.out.println(Arrays.toString(countDigits(numbers)));
    }
}
```

입력:

```text
5
3 1 3 0 3
```

출력:

```text
[1, 1, 0, 3, 0, 0, 0, 0, 0, 0]
```

`countDigits`는 배열을 한 번만 훑으므로 O(n)입니다.

## 예제 2. 처음으로 다시 나온 숫자 (10분)

0 이상 1000 이하인 정수 배열에서 앞에 나온 적이 있는 숫자를 처음 만나면 그 숫자를 반환합니다. 없으면 -1을 반환합니다.

```java
import java.util.Scanner;

public class Main {
    static int firstDuplicate(int[] numbers) {
        boolean[] seen = new boolean[1001];
        for (int n : numbers) {
            if (seen[n]) {
                return n;
            }
            seen[n] = true;
        }
        return -1;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] numbers = new int[n];
        for (int i = 0; i < n; i++) {
            numbers[i] = sc.nextInt();
        }
        System.out.println(firstDuplicate(numbers));
    }
}
```

입력:

```text
5
5 2 7 2 5
```

출력:

```text
2
```

둘째 줄에 겹치는 숫자가 없으면 `-1`이 나옵니다. 예를 들어 `3`과 `1 2 3`을 차례로 입력하면 됩니다. `firstDuplicate`도 배열을 한 번만 훑으므로 O(n)입니다.

## 보지 않고 다시 쓰기 (20분)

1. 예제 두 개의 메서드를 보지 않고 다시 씁니다. `main`의 입력 코드는 복사해서 써도 됩니다.
2. 예제 2를 이중 반복문으로 풀면 시간 복잡도가 얼마인지 적습니다.
3. 값이 최대 10억이면 예제 1의 방법을 쓰기 어려운 이유를 적습니다. 이 경우에 쓰는 HashMap은 2단계 첫 유형인 해시에서 배웁니다.
