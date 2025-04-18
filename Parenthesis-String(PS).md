# [PS(no.9012)](https://www.acmicpc.net/problem/5430)

## 문제

```
괄호 문자열(Parenthesis String, PS)은 두 개의 괄호 기호인 ‘(’ 와 ‘)’ 만으로 구성되어 있는 문자열이다. 그 중에서 괄호의 모양이 바르게 구성된 문자열을 올바른 괄호 문자열(Valid PS, VPS)이라고 부른다. 한 쌍의 괄호 기호로 된 “( )” 문자열은 기본 VPS 이라고 부른다. 만일 x 가 VPS 라면 이것을 하나의 괄호에 넣은 새로운 문자열 “(x)”도 VPS 가 된다. 그리고 두 VPS x 와 y를 접합(concatenation)시킨 새로운 문자열 xy도 VPS 가 된다. 예를 들어 “(())()”와 “((()))” 는 VPS 이지만 “(()(”, “(())()))” , 그리고 “(()” 는 모두 VPS 가 아닌 문자열이다. 

여러분은 입력으로 주어진 괄호 문자열이 VPS 인지 아닌지를 판단해서 그 결과를 YES 와 NO 로 나타내어야 한다. 
```
![image](https://github.com/user-attachments/assets/502c7912-be37-4ffc-970c-437c8e03f5a2)

## 어려웠던부분
```
크게 어려웠던 부분은 없었지만 스택을 사용하며 ')' 인경우 참인지 거짓인지 판단하는 부분을 조금 신경썼다.

    public boolean ps(String str) {
        allPop();

        for (char c : str.toCharArray()){
            switch (c){
                case '(':
                    stack.push(c);
                    break;
                case ')': //<--- 이부분
                    if (stack.isEmpty()){
                        return false;
                    }
                    stack.pop();
                    break;
            }
        }

        return stack.isEmpty();
    }


```

## 코드
```
import java.util.Scanner;
import java.util.Stack;

public class ParenthesisString {

    private Stack<Character> stack = new Stack<Character>();

    private void allPop(){
        while (!this.stack.isEmpty()){
            stack.pop();
        }
    }

    public boolean ps(String str) {
        allPop();

        for (char c : str.toCharArray()){
            switch (c){
                case '(':
                    stack.push(c);
                    break;
                case ')':
                    if (stack.isEmpty()){
                        return false;
                    }
                    stack.pop();
                    break;
            }
        }

        return stack.isEmpty();
    }

    public static void main(String[] args) {
        ParenthesisString ps = new ParenthesisString();
        Scanner sc = new Scanner(System.in);
        int t = sc.nextInt();
        for (int i = 0; i < t; i++){
            String str = sc.next();
            System.out.println(ps.ps(str) ? "YES" : "NO");
        }
    }

}

```