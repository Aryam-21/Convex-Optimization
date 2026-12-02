# Convex-OptimizationDuality, SVM & Portfolio Optimization

Three connected tasks built on one idea: **define variables → write an objective → add constraints → verify convexity → solve → verify the solution.**

| Task | Topic | Deliverable |
|---|---|---|
| 1 | Principle of Duality | 5-minute presentation notes |
| 2 | Soft-Margin SVM (CVXPY vs scikit-learn) | `Task2_SoftMargin_SVM_CVXPY.ipynb` |
| 3 | Markowitz Portfolio Optimization | `Task3_Markowitz_Portfolio_CVXPY.ipynb` |

## Task 1: The Principle of Duality
Every optimization problem has a "shadow" problem. The **primal** pushes the answer down from above, and the **dual** pushes a guarantee up from below.
- **Weak duality** (d* ≤ p*) always holds and gives a bound.
- **Strong duality** (d* = p*) holds for convex problems under Slater's condition and gives the exact answer.
- **ML link:** duality gives SVMs their support vectors and the kernel trick, and the duality gap is a built-in convergence test.

## Task 2: Soft-Margin SVM as a Convex QP
The primal SVM is written directly in CVXPY and benchmarked against `sklearn.svm.SVC`.
- **Same hyperplane:** weights differ by about 1e-7, the bias by about 3e-7, and test predictions are identical.
- **Convergence verified four ways:** solver status, feasibility, duality gap (~1e-9) and KKT / complementary slackness. Results are consistent across CLARABEL, OSQP and SCS.
- **Penalty analysis:** C swept from 0.001 to 1000. Small C gives wide margins and many support vectors, and past C ≈ 3 the solution saturates because the classes overlap.
- **Visuals:** decision boundaries and margins for both implementations, plus an overlay showing they coincide.

## Task 3: Markowitz Mean-Variance Optimization
Minimize `γ·wᵀΣw − μᵀw` subject to `Σw = 1` and `w ≥ 0`, a convex QP over 8 asset classes.
- **Solver report:** status `OPTIMAL`, with optimal weights displayed. A moderate risk-averse investor (γ = 3) gets 6.29% expected return at 7.84% volatility.
- **Verified:** matches SciPy SLSQP, beats 200,000 random portfolios, and satisfies KKT conditions with a shadow price on the budget.
- **Risk-return analysis:** 70-point risk-aversion sweep, efficient frontier, min-variance and max-Sharpe portfolios, and weight-allocation plots. The max-Sharpe portfolio reaches 0.552 versus 0.471 for equal weighting.

## Run it
```bash
pip install cvxpy scikit-learn scipy pandas matplotlib jupyter
jupyter notebook
```
Open a notebook and choose **Restart & Run All**. Outputs are already saved in each file.