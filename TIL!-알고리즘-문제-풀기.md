프로그래머스 1단계
문제1.
자연수 n이 주어지면 n의 각 자릿수의 합을 구해서 return 한s solution함수를 만들어주세요.
풀이
`import java.util.*`
`public class Solution {`
 `public int solution(int n){`
 `int answer= 0;`
 `while(n>0){`
 `answer+=n%10;`
 `n/=10;`
 `}`
 `return answer;`
 `}`
`}`

while문을 써서 n이 0이 되기 전까지 나머지계산을 answer에 더하고, 10씩 나눠서 줄여내는 방법이다.

문제2
Arrays.sort(arr)에 문제가 있다고 채점 못받았다. 질문도 안등록되서 빡쳐서 그냥 이렇게만ㅇ ㅗㄹ림

`import.java.util.*;`
`class Solution {`
    `public boolean solution(int[] arr) {`
        `boolean answer = true;`
        `Arrays.sort(arr);`
        `for(int i=0; i<arr.length; i++){`
        `if(i+1!=arr[i]){`
        `answer=false;`
        `break;`
`}`
`}`

        `return answer;`
    `}`
`}`
