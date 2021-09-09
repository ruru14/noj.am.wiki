# References

나중에 보고 참고하는 용도로, 각 문제를 풀 때 사용한 방법을 간략히 기술


***

1018 : 체스판 다시 칠하기 (https://www.acmicpc.net/problem/1018)

문제 내용 : N * M의 보드가 주어졌을 때, 최소한의 수정을 해서 체스판 모양을 만들기

N * M의 문자열 입력을 받기 위해 `string`과 `vector`를 사용

***

1259 : 펠린드롬수 (https://www.acmicpc.net/problem/1259)

문제 내용 : 입력받은 숫자가 뒤집어도 똑같은가?

입력받은 문자열 (문제에서는 정수)을 쪼갤 필요가 있을 때

***

1260 : DFS와 BFS (https://www.acmicpc.net/problem/1260)

문제 내용 : 그래프가 주어지고 (가중치X) DFS와 BFS로 탐색한 결과를 출력하기

Queue를 이용한 BFS 구현

Stack을 이용한 DFS 구현

재귀호출을 이용한 DFS 구현

인접리스트 사용

***

1406 : 에디터 (https://www.acmicpc.net/problem/1406)

문제 내용 : 주어진 문자열에 대한 간단한 편집기능 만들기

문자열 버퍼, C++ STL iterator 활용

***

1463 : 1로 만들기 (https://www.acmicpc.net/problem/1463)

문제 내용 : 주어진 숫자를 주어진 규칙에 따라 1로 만드는 최소의 방법

DP문제 : 재귀호출 (feat. 메모이제이션)


***

1654 : 랜선 자르기 (https://www.acmicpc.net/problem/1654)

2805 : 나무 자르기 (https://www.acmicpc.net/problem/2805)

문제 내용 : 주어진 값들을 M으로 잘라서 (or 나눠서) 목표하는 값이 되는 M 찾기

이분 탐색 이용

***

1753 : 최단경로 (https://www.acmicpc.net/problem/1753)

문제 내용 : 유향 그래프 (가중치O)가 주어졌을 때, 최단경로 구하기)

다익스트라 사용

***

1920 : 수 찾기 (https://www.acmicpc.net/problem/1920)

문제 내용 : 주어진 리스트에서 특정 값 찾기

이분 탐색 이용

***

2042 : 구간 합 구하기 (https://www.acmicpc.net/problem/2042)

11658 : 구간 합 구하기 3 (https://www.acmicpc.net/problem/11658)

문제 내용 (2042) : 자연수 배열이 주어지고, 이 배열이 지속적으로 수정되었을 때의 구간 합 구하기

문제 내용 (11658) : 2042문제를 2차원으로 확장했을 때의 구간 합 구하기

Fenwick Tree 사용

***

10999 : 구간 합 구하기 2 (https://www.acmicpc.net/problem/10999)

16975 : 수열과 쿼리 21 (https://www.acmicpc.net/problem/16975)

문제 내용 : 지속적으로 수정되는 수열에 대한 점 값 (16975), 구간 합 (10999) 구하기

Fenwick Tree에 대한 Lazy Propagation 사용

***

2108 : 통계학 (https://www.acmicpc.net/problem/2108)

문제 내용 : 주어진 정수 N개에 대하여 대푯값 (산술평균, 중앙값, 최빈값, 범위) 찾기

C++ STL `pair`에 대한 정렬함수를 따로 정의 (첫번째 값에 대한 오름차순, 두번째 값에 대한 내림차순)

문제 내용 중 최빈값이 중복될 경우 두 번째로 작은 값을 찾아야 했음

***

2579 : 계단 오르기 (https://www.acmicpc.net/problem/2579)

9095 : 1, 2, 3 더하기 (https://www.acmicpc.net/problem/9095)

11726 : 2 * n 타일링 (https://www.acmicpc.net/problem/11726)

문제 내용 : 주어진 조건에 맞는 값 구하기

DP문제 : 점화식 이용

***


2775 : 부녀회장이 될 테야 (https://www.acmicpc.net/problem/2775)

문제 내용 : 규칙을 찾아서 입력에 맞는 정답을 출력

파스칼의 삼각형 : https://www.acmicpc.net/board/view/52302

***

9663 : N-Queen (https://www.acmicpc.net/problem/9663)

문제 내용 : N × N인 체스판 위에 퀸 N개를 서로 공격할 수 없게 놓기

백트래킹 이용

***

10826 : 피보나치 수 4 (https://www.acmicpc.net/problem/10826)

문제 내용 : 피보나치 수 구하기 (10000번째까지)

문자열 덧셈 구현 (주판?)


***

11003 : 최솟값 찾기 (https://www.acmicpc.net/problem/11003)

문제 내용 : 주어진 수열의 부분수열에서의 최솟값 찾기

슬라이딩 윈도우

***

1927 : 최소 힙 (https://www.acmicpc.net/problem/1927)

11279 : 최대 힙 (https://www.acmicpc.net/problem/11279)

문제 내용 : 최소 힙, 최대 힙 구현하기

최소 힙, 최대 힙 구현

***

12813 : 이진수 연산 (https://www.acmicpc.net/problem/12813)

문제 내용 : 두 이진수 (10만 비트)에 대한 비트 연산 수행 (&, |, ^, ~)

C++ STL `bitset` 이용

***

14889 : 스타트와 링크 (https://www.acmicpc.net/problem/14889)

문제 내용 : 주어진 값들을 적절하게 배분하여, 차이가 최소한이 되는 두 묶음을 만들기

Combination 이용

***

15829 : Hashing (https://www.acmicpc.net/problem/15829)

문제 내용 : 주어진 문자열(영소문자)을 해싱하기 (해싱 알고리즘 제공)

해싱 알고리즘 참고 / 모듈로 연산 참고

***
