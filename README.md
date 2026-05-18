 1. What role do weights and biases play in the model?
Weights: These act as the "importance" or "strength" of each input feature. During training, the network adjusts weights to determine which factors (like tenure_months or satisfaction_score) are the strongest predictors of customer churn.

Biases: Biases allow the activation function to shift. They ensure that even if all input features are zero, the neuron can still output a value. This provides the flexibility needed to fit the model to the data more accurately.
2. Why is an activation function required?
Without an activation function (like ReLU), the entire neural network would just be a series of linear calculations. No matter how many layers you add, it would behave like a simple linear regression model.

Non-linearity: Activation functions introduce "non-linearity," allowing the network to learn complex, non-straight-line relationships in your data (e.g., a customer might only churn if both charges are high and satisfaction is low).
3. What happens when the learning rate is too high or too low?
Too High (e.g., 0.1): As you likely saw in your "High LR" experiment, the model may "overshoot" the optimal solution. The loss might fluctuate wildly, or the model might fail to converge entirely, leading to poor accuracy.

Too Low (e.g., 0.0001): The model becomes incredibly slow to learn. It might take thousands of epochs to reach a good result, or it might get stuck in a "local minimum" before finding the best possible accuracy.

4. Did your model show signs of underfitting or overfitting?
Check your results: * Overfitting: If your Training Accuracy was much higher (e.g., 95%) than your Validation Accuracy (e.g., 75%), your model was overfitting—it was "memorizing" the training data rather than "learning" general patterns.

Underfitting: If both accuracies were low (e.g., both around 50-60%), the model was underfitting—it was too simple to understand the data.

Observation: Typically, with 2000 rows and a 2-layer network, the "Baseline" model usually shows a healthy balance, but if the "Wider Network" (64 neurons) had a large gap between Train and Val accuracy, that is a clear sign of overfitting.