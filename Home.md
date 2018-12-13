* 배열과 스플릿을 이용한 원하는 구구단 만들기

Scanner scan = new Scanner(System.in);
String a = scan.nextLine();

String[] b = a.split(",");

int f = Integer.parseInt(b[0]);
int s = Integer.parseInt(b[1]);

for (int i = 2; i < f + 1; i++) {
for (int j = 1; j < s + 1; j++) {
System.out.println(i + " * " + j);
	}
	}