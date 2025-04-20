# [Stack(no.10828)](https://www.acmicpc.net/problem/10828)

![image](https://github.com/user-attachments/assets/f3c6af09-01ee-41aa-93c5-ff32a7f222e7)


```

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.ArrayList;
import java.util.List;
import java.util.StringTokenizer;


public class MyStack {
    List<Integer> stack;

    public MyStack() {
        this.stack = new ArrayList<>();
    }

    public void push(int num) {
        this.stack.add(num);
    }

    public int pop() {
        if (this.stack.size() == 0) {
            return -1;
        }
        return this.stack.remove(this.stack.size() - 1);
    }

    public int size() {
        return this.stack.size();
    }

    public int empty() {
        if (this.stack.size() == 0) {
            return 1;
        }
        return 0;
    }

    public int top() {
        if (this.stack.size() == 0) {
            return -1;
        }
        return this.stack.get(this.stack.size() - 1);
    }

    public static void main(String[] args) throws IOException {
        MyStack stack = new MyStack();
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StringBuilder sb = new StringBuilder();
        int testCase = Integer.parseInt(br.readLine());

        for(int i = 0; i < testCase; i++) {
            StringTokenizer st = new StringTokenizer(br.readLine());
            String command = st.nextToken();
            switch (command) {
                case "push":
                    stack.push(Integer.parseInt(st.nextToken()));
                    break;
                case "pop":
                    sb.append(stack.pop()).append('\n');
                    break;
                case "size":
                    sb.append(stack.size()).append('\n');
                    break;
                case "empty":
                    sb.append(stack.empty()).append('\n');
                    break;
                case "top":
                    sb.append(stack.top()).append('\n');
                    break;
            }
        }
        System.out.println(sb);
    }
}

```