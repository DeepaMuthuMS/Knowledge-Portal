# Knowledge-Portal
import matplotlib.pyplot as plt

plt.scatter(model.fittedvalues, model.resid)
plt.axhline(y=0)
plt.xlabel("Predicted Overall Satisfaction")
plt.ylabel("Residuals")
plt.title("Residuals vs Fitted Values")
plt.show()


<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/707df25b-b477-406b-b390-398e25a95c56" />
