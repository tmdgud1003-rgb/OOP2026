<img width="840" height="597" alt="image" src="https://github.com/user-attachments/assets/53200b45-e347-4439-a1e4-f7a6f9630edb" />
# OOP2026
### Homework1
```java
package homework;

public class homework {
	public static void main(String []args){
		int n = 10;
        System.out.println("");
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= i; j++) {
                System.out.print("#");
            }
            System.out.println("");
        }

        for (int i = n; i >= 1; i--) {
            for (int j = 1; j <= i; j++) {
                System.out.print("#");
            }
            System.out.println("");
        }

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= n - i; j++) {
                System.out.print(" ");
            }
            for (int k = 1; k <= i; k++) {
                System.out.print("#");
            }
            System.out.println("");
        }

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j < i; j++) {
                System.out.print(" ");
            }
            for (int k = 1; k <= n - i + 1; k++) {
                System.out.print("#");
            }
            System.out.println();
        }
    }
}
```
<img width="1273" height="807" alt="계단형식별모양출력" src="https://github.com/user-attachments/assets/23fcd546-1bea-4b22-9cdb-839d3b9f0cef" />

### Homework2

```java

	public class homework {
		public static void main(String[] args) 
		{
		    int n = 20; 

		     int prev = 0, curr = 1;

		    System.out.print(prev + " ");
		    System.out.print(curr + " ");

		    for (int i = 2; i < n; i++) {
		        int next = prev + curr;
		        System.out.print(next + " ");
		        prev = curr;
		        curr = next;
		    }

		    // TODO Auto-generated method stub
		} 
	}
```
<img width="1296" height="388" alt="피보나치수열" src="https://github.com/user-attachments/assets/7b8ab64e-2a55-456a-b705-6c4a08538fcc" />

### Homework3

```java

	public class homework {
		public static void main(String[] args)
		{
		    float val1 = 1;
		    float val2 = 2;

		    for (int i = 0; i < 20; i++) {
		        float value = val2 / val1;
		        System.out.println(val2 + "/" + val1 + " = " + value);
		        float temp = val1;
		        val1 = val2;
		        val2 = temp + val2;
		    }
		}
	}
```
<img width="1255" height="446" alt="황금비율계산출력" src="https://github.com/user-attachments/assets/8376156d-d3bc-40b1-bdc8-fd7e960b55e3" />

### Homework4
```java
package homework1;

public class homework1 {
	public static void main(String[] args) {
		for (int j = 1; j <= 9; j++) {
            for (int i = 1; i <= 9; i++) {
                System.out.printf("%d*%d=%-2d  ", i, j, (i * j));
            }
            System.out.println();
        }
    }
}
```
<img width="1720" height="815" alt="구구단출력" src="https://github.com/user-attachments/assets/4c2cec7b-a0ca-4c5a-8e53-6a4e3bead1d7" />

### Homework5
```java
public class homework {
		public static void main(String[] args) {
		    int i, n = 100, sign = 1;
		    double sum = 0;
		    
		    for (i = 0; i < n; i++) {
		        sum += sign * 1.0 / ((2.0 * i + 1.0) * Math.pow(3.0, i));
		        sign *= -1;
		    }
		    
		    System.out.println(sum * Math.sqrt(12)); 
		}
	}
```
<img width="907" height="250" alt="원주율계산" src="https://github.com/user-attachments/assets/932560e3-849f-4c68-94fe-7668b51f5459" />


### Homework6
```java
package homework1;

public class homework1 {
	public static void main(String []args){
		int rows = 7;
        int[][] binomial = new int[rows][];

        for (int n = 0; n < rows; n++) {
            binomial[n] = new int[n + 1];
            binomial[n][0] = 1;
            binomial[n][n] = 1;

            for (int k = 1; k < n; k++) {
                binomial[n][k] = binomial[n - 1][k - 1] + binomial[n - 1][k];
            }
        }

        System.out.println(" 이항계수 ");
        for (int n = 0; n < rows; n++) {
            for (int k = 0; k <= n; k++) {
                System.out.print(binomial[n][k] + " ");
            }
            System.out.println();
        }
    }
}
```
<img width="886" height="476" alt="스크린샷 2026-09-15 142431" src="https://github.com/user-attachments/assets/5f6334c7-e1ef-4636-8fa0-87cc49a9ed2d" />

### Homework7
```java

	public class homework {
		    public static void main(String[] args) {
		        int data[] = new int[20];
		        for (int i = 0; i < 20; i++)
		            data[i] = (int)(Math.random() * 100);

		        System.out.println("정렬 전");
		        for (int i = 0; i < 20; i++)
		            System.out.print(data[i] + " ");
		        System.out.println();

		        // 선택 정렬 (Selection Sort)
		        for (int i = 0; i < 19; i++) {
		            int min = i;
		            for (int j = i + 1; j < 20; j++) {
		                if (data[j] < data[min])
		                    min = j;
		            }
		            int temp = data[i];
		            data[i] = data[min];
		            data[min] = temp;
		        }

		        System.out.println("정렬 후");
		        for (int i = 0; i < 20; i++)
		            System.out.print(data[i] + " ");
		        System.out.println();
		    }
		}
```
<img width="1300" height="487" alt="소팅알고리즘출력" src="https://github.com/user-attachments/assets/6c19fd13-bdae-4fbd-b058-3b2773b5736d" />


### Homework8
```java

	public class homework {
		    public static void main(String[] args) {
		        int students = 30; 
		        int subjects = 4;  

		        int[][] score = new int[students][subjects];

		        for (int i = 0; i < students; i++) {
		            for (int j = 0; j < subjects; j++) {
		                score[i][j] = (int) (Math.random() * 101);
		            }
		        }

		        System.out.println("=====================================================");
		        System.out.printf("%-4s\t%-4s\t%-4s\t%-4s\t%-4s\t%-5s\t%-5s%n", 
		                          "번호", "국어", "영어", "수학", "과학", "총점", "평균");
		        System.out.println("=====================================================");

		        for (int i = 0; i < students; i++) {
		            int sum = 0;

		            System.out.printf("%2d번\t", (i + 1));

		            for (int j = 0; j < subjects; j++) {
		                System.out.printf("%3d\t", score[i][j]);
		                sum += score[i][j];
		            }

		            double avg = (double) sum / subjects;

		            System.out.printf("%4d\t%5.1f%n", sum, avg);
		        }
		        System.out.println("=====================================================");
		    }
		}

```

<img width="1536" height="649" alt="과국영수과학성적출력" src="https://github.com/user-attachments/assets/53f5b2fb-155f-4bfb-b23b-1ddace10f2ac" />


### Homework10
```java

	public class homework {
		public static void main(String[] args) {
			// TODO Auto-generated method stub
			int array_count, max_value, bin_size, display_scale, hist_size;
			if(args.length !=4)
				return;
			array_count = Integer.parseInt(args[0]);
			max_value = Integer.parseInt(args[1]);
			bin_size = Integer.parseInt(args[2]);
			display_scale = Integer.parseInt(args[3]);
			hist_size = max_value/bin_size;
			
			int[] arr = new int[array_count];
			int[] hist = new int[hist_size];
			for (int i=0; i<array_count; i++) {
				arr[i] = (int) (Math.random()*max_value);
			}
			for (int i=0; i<array_count; i++) {
				System.out.print(arr[i] + " ");  
			}
			System.out.println();  
			
			for (int i=0; i<array_count; i++) {
				hist[arr[i]/bin_size]++;
			}
			for (int i=0; i<hist_size; i++) {
				System.out.print(hist[i] + " ");  
			}
			System.out.println();  
		}
	}
```

<img width="1550" height="671" alt="도수분포표만들기" src="https://github.com/user-attachments/assets/e560e5be-f00b-4071-bbc3-7d60c17c4dbe" />

### Homework11
```java
import java.util.Arrays;

public class homework {
    public static void main(String[] args) {
        int array_count;
        if (args.length >= 1) {
            array_count = Integer.parseInt(args[0]);
        } else {
            array_count = 7;
        }

        int[] arr = new int[array_count];
        for (int i = 0; i < array_count; i++) {
            arr[i] = (int) (Math.random() * 100) + 1;
        }
        System.out.print("Data: ");
        for (int i = 0; i < array_count; i++) {
            System.out.print(arr[i] + " ");
        }
        System.out.println("\n-------------------------------------------");

        double sum = 0;
        for (int i = 0; i < array_count; i++) {
            sum += arr[i];
        }
        double arithmeticMean = sum / array_count;
        System.out.printf("Arithmetic Mean : %.4f\n", arithmeticMean);

        double logSum = 0;
        for (int i = 0; i < array_count; i++) {
            logSum += Math.log(arr[i]);
        }
        double geometricMean = Math.exp(logSum / array_count);
        System.out.printf("Geometric Mean  : %.4f\n", geometricMean);
        double reciprocalSum = 0;
        for (int i = 0; i < array_count; i++) {
            reciprocalSum += 1.0 / arr[i];
        }
        double harmonicMean = array_count / reciprocalSum;
        System.out.printf("Harmonic Mean   : %.4f\n", harmonicMean);
        int[] sortedArr = arr.clone(); 
        Arrays.sort(sortedArr);

        double median;
        if (array_count % 2 == 1) {
            median = sortedArr[array_count / 2];
        } else {
            median = (sortedArr[(array_count / 2) - 1] + sortedArr[array_count / 2]) / 2.0;
        }
        System.out.printf("Median          : %.4f\n", median);
    }
}
```

<img width="1550" height="827" alt="산술평균(arithmetic), 기하평균(geometric), 조화평균(harmonic), 중앙값(median) 계산하기" src="https://github.com/user-attachments/assets/599817b2-1981-4878-aa6f-b74739c4b8c0" />

### Homework13
```java
import java.util.Scanner;

public class homework {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        while (true) {
            System.out.print("수식 입력 >> ");
            String input = scanner.nextLine().trim();

            if (input.equals("q")) {
                System.out.println("종료합니다.");
                break;
            }
            String[] arr = input.split(" ");
            if (arr.length == 3) {
                int a = Integer.parseInt(arr[0]);
                String op = arr[1];
                int b = Integer.parseInt(arr[2]);

                int result = calc(a, op, b);
                System.out.println("결과: " + result);
            }
            else if (arr.length == 5) {
                int a = Integer.parseInt(arr[0]);
                String op1 = arr[1];
                int b = Integer.parseInt(arr[2]);
                String op2 = arr[3];
                int c = Integer.parseInt(arr[4]);
                int firstResult = calc(a, op1, b);
                int result = calc(firstResult, op2, c);

                System.out.println("결과: " + result);
            } else {
                System.out.println("형식이 맞지 않습니다. 띄어쓰기를 확인하세요.");
            }
        }
        scanner.close();
    }
    static int calc(int n1, String op, int n2) {
        if (op.equals("+")) return n1 + n2;
        if (op.equals("-")) return n1 - n2;
        if (op.equals("#")) return n1 * n2;
        if (op.equals("/")) return n1 / n2;
        return 0;
    }
}
```
<img width="1533" height="794" alt="계산기" src="https://github.com/user-attachments/assets/a403f414-51ac-4113-99a6-f6b14a782850" />
### Homework 14
```java
class Numbers {
    int num[];

    Numbers(int num[]) {
        this.num = num;
    }

    double getTotal() {
        double sum = 0;
        for (int i = 0; i < num.length; i++) {
            sum += num[i];
        }
        return sum;
    }

    double getArithmaticMean() {
        return getTotal() / num.length;
    }

    double getHarmonicMean() {
        double sumOfReciprocals = 0;
        for (int i = 0; i < num.length; i++) {
            if (num[i] == 0) continue; 
            sumOfReciprocals += 1.0 / num[i];
        }
        return num.length / sumOfReciprocals;
    }

    double getGeometricMean() {
        double logSum = 0;
        for (int i = 0; i < num.length; i++) {
            if (num[i] <= 0) continue;
            logSum += Math.log(num[i]);
        }
        return Math.exp(logSum / num.length);
    }
    void sorting() {
        for (int i = 0; i < num.length - 1; i++) {
            for (int j = 0; j < num.length - 1 - i; j++) {
                if (num[j] > num[j + 1]) {
                    int temp = num[j];
                    num[j] = num[j + 1];
                    num[j + 1] = temp;
                }
            }
        }
    }
    int getMedian() {
        sorting();
        int mid = num.length / 2;
        if (num.length % 2 == 1) {
            return num[mid];
        } else {
            return (num[mid - 1] + num[mid]) / 2; 
        }
    }
    void drawHistogram(int start, int end, int binCount, int scale) {
        int step = (end - start) / binCount; 
        int[] counts = new int[binCount];    

        for (int i = 0; i < num.length; i++) {
            if (num[i] >= start && num[i] < end) {
                int index = (num[i] - start) / step;
                counts[index]++;
            }
        }

        for (int i = 0; i < binCount; i++) {
            int rangeStart = start + (i * step);
            int rangeEnd = rangeStart + step - 1;
            System.out.printf("%2d~%2d\t", rangeStart, rangeEnd);

            int barLength = counts[i] / scale; // scale(눈금 단위)만큼 나누어 # 개수 결정
            for (int j = 0; j < barLength; j++) {
                System.out.print("#");
            }
            System.out.println();
        }
    }
    void display() {
        System.out.printf("%3d :", num.length);
        for (int i = 0; i < num.length; i++) {
            System.out.printf("%3d ", num[i]);
        }
        System.out.println();
    }
}

public class NumbersTest {
    public static void main(String[] args) {
        int size = 100;
        int data[] = new int[size];
        for (int i = 0; i < size; i++) {
            data[i] = (int) (Math.random() * 100);
        }

        Numbers obj = new Numbers(data);
        obj.display();
        System.out.printf("Arithmetic Mean : %5.2f\n", obj.getArithmaticMean());
        System.out.printf("Geometric Mean  : %5.2f\n", obj.getGeometricMean());
        System.out.printf("Harmonic Mean   : %5.2f\n", obj.getHarmonicMean());
        System.out.printf("Median          : %d\n", obj.getMedian());
        obj.drawHistogram(0, 100, 10, 1); 
    }
}
```
<img width="840" height="597" alt="image" src="https://github.com/user-attachments/assets/ff7a0f61-4bf1-4c5f-bb07-233eaf3428b0" />

### Homework 2048game
```java
import java.util.ArrayList;
import java.util.Random;
import java.util.Scanner;

public class test2048 {

    private static final int SIZE = 4;
    private int[][] board;
    private int score;
    private Random random;

    public test2048() {
        board = new int[SIZE][SIZE];
        score = 0;
        random = new Random();
        addRandomTile(); 
        addRandomTile();
    }

    private void addRandomTile() {
        ArrayList<int[]> emptyCells = new ArrayList<>();

        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                if (board[r][c] == 0) {
                    emptyCells.add(new int[]{r, c});
                }
            }
        }
        if (emptyCells.isEmpty()) return;

        int[] pos = emptyCells.get(random.nextInt(emptyCells.size()));
        board[pos[0]][pos[1]] = (random.nextInt(10) == 0) ? 4 : 2;
    }

    private int[] slideAndMerge(int[] row) {
        ArrayList<Integer> list = new ArrayList<>();
        
        for (int num : row) {
            if (num != 0) list.add(num);
        }

        for (int i = 0; i < list.size() - 1; i++) {
            if (list.get(i).equals(list.get(i + 1))) {
                int mergedValue = list.get(i) * 2;
                list.set(i, mergedValue); 
                list.remove(i + 1); 
                score += mergedValue;
            }
        }

        int[] newRow = new int[SIZE];
        for (int i = 0; i < list.size(); i++) {
            newRow[i] = list.get(i);
        }
        return newRow;
    }

    public boolean move(char direction) {
        int[][] oldBoard = copyBoard();

        if (direction == 'a' || direction == 'A') {
            for (int r = 0; r < SIZE; r++) {
                board[r] = slideAndMerge(board[r]);
            }
        } else if (direction == 'd' || direction == 'D') {
            rotateBoard();
            rotateBoard(); 
            for (int r = 0; r < SIZE; r++) board[r] = slideAndMerge(board[r]);
            rotateBoard();
            rotateBoard();
        } else if (direction == 'w' || direction == 'W') {
            rotateBoard();
            rotateBoard();
            rotateBoard(); 
            for (int r = 0; r < SIZE; r++) board[r] = slideAndMerge(board[r]);
            rotateBoard();
        } else if (direction == 's' || direction == 'S') {
            rotateBoard(); 
            for (int r = 0; r < SIZE; r++) board[r] = slideAndMerge(board[r]);
            rotateBoard();
            rotateBoard();
            rotateBoard();
        } else {
            return false;
        }

        if (!isSameBoard(oldBoard, board)) {
            addRandomTile();
            return true;
        }
        return false;
    }

    private void rotateBoard() {
        int[][] rotated = new int[SIZE][SIZE];
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                rotated[c][SIZE - 1 - r] = board[r][c];
            }
        }
        board = rotated;
    }
    private int[][] copyBoard() {
        int[][] copy = new int[SIZE][SIZE];
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                copy[r][c] = board[r][c];
            }
        }
        return copy;
    }
    private boolean isSameBoard(int[][] b1, int[][] b2) {
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                if (b1[r][c] != b2[r][c]) return false;
            }
        }
        return true;
    }
    public boolean isGameOver() {
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                if (board[r][c] == 0) return false; 
                if (c < SIZE - 1 && board[r][c] == board[r][c + 1]) return false; 
                if (r < SIZE - 1 && board[r][c] == board[r + 1][c]) return false; 
            }
        }
        return true;
    }

    public void printBoard() {
        System.out.println("\n========================= SCORE: " + score);
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                if (board[r][c] == 0) {
                    System.out.printf("%6s", ".");
                } else {
                    System.out.printf("%6d", board[r][c]);
                }
            }
            System.out.println("\n");
        }
        System.out.println("이동: W(위), A(왼쪽), S(아래), D(오른쪽) / 종료: Q");
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        test2048 game = new test2048();

        while (true) {
            game.printBoard();

            if (game.isGameOver()) {
                System.out.println("게임 오버! 최종 점수: " + game.score);
                break;
            }

            System.out.print("방향 입력 > ");
            String input = scanner.next();
            char key = input.charAt(0);

            if (key == 'q' || key == 'Q') {
                System.out.println("게임을 종료합니다.");
                break;
            }

            game.move(key);
        }
        scanner.close();
    }
}
```

<img width="1539" height="822" alt="image" src="https://github.com/user-attachments/assets/23f643ed-b178-455b-8cbc-4abdb86635e3" />




