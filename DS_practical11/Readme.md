# Practical 11: Sunspot Data with a Gamma Model

## Aim
To analyze monthly sunspot data using a Gamma distribution, apply the Metropolis sampling algorithm, and predict the parameters **a (shape)** and **b (scale)**.

## Dataset
- File: `sunspots.csv`
- Total Records: 3239
- Time Period: January 1749 to November 2018
- Data: Monthly mean total sunspot numbers.

## Requirements
Install the following Python libraries:

```bash
pip install numpy pandas matplotlib scipy jupyter
```

## Practical Steps

### Step 1: Import Libraries and Load Dataset
- Import NumPy, Pandas, Matplotlib, and SciPy.
- Load the sunspots dataset.
- Convert dates into the proper date format.
- Extract monthly sunspot counts.

### Step 2: Plot Sunspot Data
- Plot monthly sunspot numbers over the years.
- Calculate the average sunspot count.
- Identify the highest sunspot value.

### Step 3: Apply Gamma Model
- Divide the dataset into 12-year blocks.
- Calculate the average sunspot profile.
- Fit a Gamma curve to understand the sunspot cycle pattern.

### Step 4: Histogram of Sunspot Counts
- Add 1 to the sunspot counts because the Gamma distribution does not accept zero values.
- Plot a histogram.
- Fit a Gamma distribution to the data.
- Calculate shape and scale parameters.

### Step 5: Metropolis Sampling
- Implement the Metropolis algorithm.
- Estimate Gamma parameters using three groups:
  - First 50 samples
  - All samples
  - Last 50 samples
- Compare the sampling results.

### Step 6: Trace Plots and Histograms
- Plot the trace of parameters a and b.
- Remove the first 1500 samples as burn-in.
- Plot histograms of the remaining samples.
- Calculate the mean and standard deviation.

### Step 7: Prediction of Parameters
- Predict the values of a and b.
- Calculate their 95% confidence intervals.
- Predict future monthly sunspot counts.
- Compare observed and predicted distributions.

## Results

| Parameter | Estimated Value |
|---|---:|
| Gamma Shape (a) | 1.410 |
| Gamma Scale (b) | 53.301 |
| Observed Mean | 74.08 |
| Predicted Mean | 74.13 |

### Final Conclusion
The Gamma distribution successfully models the monthly sunspot count data. The Metropolis sampling algorithm estimates the shape and scale parameters. The predicted mean is approximately 74.13, which is close to the observed mean of 74.08.

The results show that the Gamma model can be used to understand the distribution and predict monthly sunspot counts.
 
## How to Run

1. Download or clone the project.
2. Keep `sunspots.csv` inside the `Datasets` folder.
3. Open the Jupyter Notebook.
4. Install the required libraries.
5. Run all cells sequentially.

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- Jupyter Notebook
