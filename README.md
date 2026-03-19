# Java-2-
class Fib {     public static void main(String[] args) {         int n = 10, a = 0, b = 1;         for (int i = 1; i &lt;= n; i++) {             System.out.print(a + " ");             int next = a + b; a = b; b = next;         }     } }
