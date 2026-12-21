# Hi, I'm Anish

I work on machine learning for time series, mostly the part where a model
has to say how unsure it is. Lately that has meant electricity data from
ERCOT, the Texas grid.

**What I've built**

- [conformal-prediction-ercot](https://github.com/yerramsettianish0427/conformal-prediction-ercot):
  conformal prediction and conformalized quantile regression, written from the
  papers and tested on five years of hourly Texas demand. Coverage holds at 90%
  when the data is shuffled, and falls to 45% in one month when time order
  breaks the assumption behind it.
  [Interactive dashboard](https://yerramsettianish0427.github.io/conformal-prediction-ercot/)
- [ercot_dart_spread_project](https://github.com/yerramsettianish0427/ercot_dart_spread_project):
  does a miss in the wind forecast move the gap between day-ahead and real-time
  power prices? OLS with Newey-West errors, LightGBM, quantile regression,
  GARCH and SHAP.
- [task-agent-mcp](https://github.com/yerramsettianish0427/task-agent-mcp):
  an MCP server that splits a coding task into steps, has Claude make the edits,
  and commits only when the tests pass.

**Tools I use:** Python, NumPy, pandas, SciPy, scikit-learn, LightGBM, statsmodels, SHAP, pytest, the Claude API

I'm looking for data science and ML roles.
