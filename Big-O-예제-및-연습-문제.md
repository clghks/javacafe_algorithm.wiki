1. 반복문이 한개만 있다. O(N) 
```{.java}
int product(int a, int b) {
    int sum = 0;
    for (int i = 0; i < b; i++) {
        sum += a;
    }
    return sum;
}
```

2. 재귀문이 있다. _O(N^2)_ **O(N)**
```{.java}
int power(int a, int b) {
    if (b < 0) {
        return 0;
    } else if (b == 0) {
        return 1;
    } else {
        return a * power(a, b - 1);
    }
}
```

3. 반복문이 없다. O(1)
```{.java}
int mod(int a, int b) {
    if (b <= 0) {
        return -1;
    }
    int div = a / b;
    return  a - div * b;
}
```

4. 반복문이 한개만 있다. _O(N)_  **O(a/b)**
```{.java}
int div(int a, int b) {
    int count = 0;
    int sum = b;
    while (sum <= a) {
        sum += b;
        count++;
    }
    return count;
}
```

5. 
```{.java}
int sqrt(int n) {
    return sqrt_helper(n, 1, n);
}
```
```{.java}
int sqrt_helper(int n, int min, int max) {         
    if (max < min) return -1; // 제곱근이 없다           
    int guess = (min + max) / 2;                   
    if (guess * guess == n) { // 찾았다               
        return guess;                              
    } else if (guess * guess < n) {                
        return sqrt_helper(n, guess + 1, max);     
    } else {                                       
        return sqrt_helper(n, min, guess -1);      
    }          
}
```
6. 
```{.java}
int sqrt(int n) {
    for (int guess = 1; guess * guess <= n; guess++) {
        if (guess * guess == n) {
            return guess;
        }
    }
    return -1;
}
```