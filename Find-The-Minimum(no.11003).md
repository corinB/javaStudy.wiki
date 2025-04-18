# [Find The Minimum(no.11003)](https://www.acmicpc.net/problem/11003)
## 문제
```
N개의 수 A1, A2, ..., AN과 L이 주어진다.

Di = Ai-L+1 ~ Ai 중의 최솟값이라고 할 때, D에 저장된 수를 출력하는 프로그램을 작성하시오. 
이때, i ≤ 0 인 Ai는 무시하고 D를 구해야 한다.
```

![image](https://github.com/user-attachments/assets/398ae39d-4bc8-43b7-9590-0147ec43d4f3)

# 해설
```
슬라이딩 윈도우 알고리즘을 사용하여 풀었다
5 2 
4 5 1 2 3
인경우

dl = [] [4] 5 1 2 3 = 4
d2 = [4] [5] 1 2 3 = 4
d3 = 4 [5] [1] 2 3 = 1
d4 = 4 5 [1] [2] 3 = 1
d5 = 4 5 1 [2] [3] = 2

이렇게 진행된다.
따라서 4 4 1 1 2가 나온다
```


## 코드
```
import java.io.*;
import java.util.*;

public class FindTheMinimum {
    public static void main(String[] args) throws IOException {

        class Node{
            int index;
            int value;
            public Node(int index, int value){
                this.index = index;
                this.value = value;
            }
        }

        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(System.out));
        StringBuilder sb = new StringBuilder();
        StringTokenizer st = new StringTokenizer(br.readLine(), " ");

        int n = Integer.parseInt(st.nextToken());

        int l = Integer.parseInt(st.nextToken());

        //수열
        StringTokenizer st2 = new StringTokenizer(br.readLine(), " ");
        int[] arr = new int[n];

        for(int i = 0; i < n; i++) {
            arr[i] = Integer.parseInt(st2.nextToken());
        }

        //덱
        Deque<Node> deque = new LinkedList<>();

        //어짜피 0번은 무조건 들어감
        deque.add(new Node(0, arr[0]));
        sb.append(deque.peekFirst().value).append(" ");

        //정답 배열 만들기
        for(int i = 1; i < n; i++) {
            int flag = i - l;
            //덱에 넣기
            //덱에 넣을때 삽입 정렬?
            //덱의 의미가 없어짐....

            //나가야 되는 인덱스면 나가게
            if( flag >= 0 && deque.peekFirst().index == flag ){
                deque.removeFirst();
            }

            //최솟값이 나오도록 최솟값 저장
            while(!deque.isEmpty()&& deque.peekLast().value > arr[i]){
                deque.removeLast();
            }

            //윈도우 크기 전까지는 그냥 들어감
            deque.addLast(new Node(i, arr[i]));
            sb.append(deque.peekFirst().value).append(" ");
        }
        bw.write(sb.toString());
        bw.flush();
        bw.close();
        br.close();
    }
}
```