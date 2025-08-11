# Market Risk Analysis: Value at Risk (VaR) & Stress Testing

This project demonstrates a simplified **market risk modeling workflow** in Python.

---

## **Features**
- **Portfolio construction**: Apple (AAPL), Microsoft (MSFT), and S&P 500 ETF (SPY)
- **Historical simulation Value at Risk (VaR)** at 95% confidence
- **Stress testing** with a -10% market shock
- **Professional, presentation-ready plots** using Seaborn & Matplotlib
- **VaR breach detection** over time

---

## **Methodology**
1. **Data Acquisition** 
   Price data is fetched from [Yahoo Finance](https://finance.yahoo.com/) using the `yfinance` Python package.

2. **Portfolio Returns**
   Daily returns are calculated and weighted according to portfolio allocation.

3. **Historical VaR**
   - 95% confidence level
   - Historical simulation method (non-parametric)

4. **Stress Testing** 
   - Apply a hypothetical -10% market shock
   - Observe portfolio impact

5. **Visualization** 
   - Distribution of returns with VaR shading 
   - Cumulative portfolio value with stress level 
   - Timeline of VaR breaches

---

## **Example Outputs**

### **️ Portfolio Daily Returns with 95% VaR**
![Return Distribution with VaR](images/var_distribution.png)

---

### ** Portfolio Value Over Time**
![Portfolio Value Over Time](images/portfolio_value.png)

---

### **️ VaR Breaches Over Time**
![VaR Breaches Over Time](images/var_breaches.png)

---


