# Portfolio-optimization
This project implements mathematical and computational techniques to construct and optimize financial investment portfolios using Modern Portfolio Theory (MPT). By retrieving historical price data from platforms like Yahoo Finance, the program analyzes various sectoral assets to identify the optimal balance between risk and reward
The application computes key performance indicators, including the Sharpe Ratio, to measure return per unit of risk. Using computational methods like scipy.optimize, the program maps out the Efficient Frontier and calculates the exact asset weights required to achieve maximum returns with minimal volatility.The application computes key performance indicators, including the Sharpe Ratio, to measure return per unit of risk. Using computational methods like scipy.optimize, the program maps out the Efficient Frontier and calculates the exact asset weights required to achieve maximum returns with minimal volatility. Calculates expected annual returns, portfolio variance, and covariance matrices.Optimization Engine: Utilizes the SciPy library to run mean-variance optimizations: Generates scatter plots and efficient frontiers to visually demonstrate the risk-return trade-off using Matplotlib.

my coding file -
[PORTFOLIO OPTIMIZATION.ipynb](https://github.com/user-attachments/files/30820591/PORTFOLIO.OPTIMIZATION.ipynb)

The stocks and the ETF chosen are
Google, Intel Corporation, Micron Technology, Palantir and Nvdia(ETF)

The outcomes- 
The result tells us the skewness and closest movement to normal distribution of each chosen ETF and stock

<img width="573" height="444" alt="image" src="https://github.com/user-attachments/assets/8bfa001c-a563-4650-97ab-a273e8fb6bbf" />

This tells the optimal distribution and asset allocation of each asset in the given portfolio such that the portfolio can reach it maximum return and given level of minimum risk. Plotting sharpe ratio of different stock combinations in portfolio using monte carlo simulation (10000 simulations). The following graph shows each asset's optimal risk - return 

<img width="544" height="161" alt="image" src="https://github.com/user-attachments/assets/37a914b1-387e-45e9-9528-3a96657d6357" />
<img width="1395" height="1009" alt="image" src="https://github.com/user-attachments/assets/73743852-5e0b-4aa2-9ca2-fa0246f5d6b6" />
<img width="767" height="273" alt="image" src="https://github.com/user-attachments/assets/aa4396c7-d27a-4598-82f2-d33fd35256c6" />

Plotting all possible portfolios with their sharpe ratio and highlighting the maximum sharpe and minimum variance portfolios with 5000 simulations.
<img width="1107" height="701" alt="image" src="https://github.com/user-attachments/assets/04aa202f-a6b2-4631-af93-856de53a0440" />



