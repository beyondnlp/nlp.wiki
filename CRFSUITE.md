# crfsuite learn  [옵션] [학습문서]
* m 모델명
* -g N : N개의 그룹으로 학습문서를 분리
* -x : cross-validation을 하기 위한 옵션
* -p key=val :  내부의 프로퍼티를 설정하기 위한 옵션( ex> mincount설정 )
   * crfsuite learn -H 으로 설정 가능한 프로퍼티 리스트를 확인할수 있음
   * 
```
loat feature.minfreq = 0.000000;
The minimum frequency of features.
 
int feature.possible_states = 0;
Force to generate possible state features.
 
int feature.possible_transitions = 0;
Force to generate possible transition features.
 
float c1 = 0.000000;
Coefficient for L1 regularization.
 
float c2 = 1.000000;
Coefficient for L2 regularization.
 
int max_iterations = 2147483647;
The maximum number of iterations for L-BFGS optimization.
 
int num_memories = 6;
The number of limited memories for approximating the inverse hessian matrix.
 
float epsilon = 0.000010;
Epsilon for testing the convergence of the objective.
 
int period = 10;
The duration of iterations to test the stopping criterion.
 
float delta = 0.000010;
The threshold for the stopping criterion; an L-BFGS iteration stops when the
improvement of the log likelihood over the last ${period} iterations is no
greater than this threshold.
 
string linesearch = MoreThuente;
The line search algorithm used in L-BFGS updates:
{   'MoreThuente': More and Thuente's method,
    'Backtracking': Backtracking method with regular Wolfe condition,
    'StrongBacktracking': Backtracking method with strong Wolfe condition
}
 
 
int max_linesearch = 20;
The maximum number of trials for the line search algorithm.
```
* -g : 알고리즘 ( lbfgs, l2sgd, ap, pa, arow )
* -e M :  M번째 그룹만 테스트에 사용, 나머지는 학습에 사용, 출력결과에 클래스별 precision, recall, f1-score를 표시
 

(warning)cross-validation을 실행중일때는 model파일이 생성되지 않음
- 을 stdin으로 사용할수 있음