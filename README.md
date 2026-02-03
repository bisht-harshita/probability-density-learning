# Assignment : Learning a Probability Density Function

## Student Details
- Roll Number: 102317053
- Feature Used: NO₂ (Nitrogen Dioxide)

## Dataset
The dataset used for this assignment is the *India Air Quality Data* obtained from Kaggle.

Dataset link:  
https://www.kaggle.com/datasets/shrutibhargava94/india-air-quality-data

The NO₂ concentration values were extracted from the dataset and used for further analysis.

## Methodology
A roll-number-dependent nonlinear transformation was applied to the original NO₂ values:

z = x + a_r sin(b_r x)

where:
- a_r = 0.05 × (r mod 7)
- b_r = 0.3 × ((r mod 5) + 1)
- r is the roll number

The transformed data was modeled using the following probability density function:

p̂(z) = c · exp(−λ(z − μ)²)

The parameters λ, μ, and c were estimated using curve fitting based on the histogram of the transformed data.

## Results
The learned parameters of the probability density function are:

- λ (lambda) = 0.0021602591  
- μ (mu) = 19.91480687  
- c = 0.0271396134  

## Tools and Libraries
- Python
- NumPy
- Pandas
- Matplotlib
- SciPy

## Conclusion
The assignment successfully demonstrates learning a probability density function from transformed real-world air quality data using parameter estimation techniques.
