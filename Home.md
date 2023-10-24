# EIS Toolkit implementation status

Status symbols:
* 🟩 = Completed
* 🟦 = In process / in review
* 🟥 = Not yet started

## Raster processing

| Tool | Status |
|---|---|
| Reproject raster| 🟩 |
| Resample raster | 🟩 |
| Clip raster | 🟩 |
| Snap raster | 🟩 |  
| Window raster | 🟩 |  
| Unify rasters | 🟩 |  
| Surface derivatives | 🟦 |  
| Extract values from raster | 🟩 |  
| Reclassify raster | 🟦 |  
| Create constant raster | 🟩 |  
| Unique conditions grid | 🟦 |  
| Distance to anomaly | 🟥 | 


## Vector processing

| Tool | Status |
|---|---|
| Reproject vector | 🟩 |
| Interpolation - IDW | 🟩 |
| Interpolation - kriging | 🟩 |
| Density computation | 🟩 |
| Distance computation | 🟩 |
| Calculate geometry | 🟥 |
| Extract shared lines | 🟥 |
| Cell-based association | 🟩 |
| Rasterize | 🟩 |


## Exploratory analyses

| Tool | Status |
|---|---|
| PCA | 🟩 |
| Autoencoder | 🟦 |
| SOM | 🟦 |
| Mahalanobis similarity | 🟦 |
| Mini-Unet | 🟦 |
| Generative adversial network | 🟦 |
| K-means clustering | 🟩 |
| DBSCAN | 🟩 |
| Descriptive statistics | 🟩 |
| Statistical hypothesis tests | 🟦 |
| Basic plots (scatter, line, bar, hist, kde, ecdf, heatmap, pairplot, regrplot) | 🟩 |
| Parallel coordinates plot | 🟩 |
| Feature importance | 🟦 |


## Data transformations

| Tool | Status |
|---|---|
| Binarize | 🟩 |
| Winsorize | 🟩 |
| Logarithmic | 🟩 |
| Min-max | 🟩 |
| Z-score normalize | 🟩 |
| Clip transform | 🟩 |
| One-hot encode | 🟥 |
| CoDa | 🟥 |


## Training data tools

| Tool | Status |
|---|---|
| Balance data (SMOTETomek) | 🟩 |
| Data sampler | 🟦 |
| Split training data | 🟦 |


## Prediction

| Tool | Status |
|---|---|
| Fuzzy overlay | 🟩 |
| Weights of evidence | 🟩 |
| MLP (multilayer perceptron) | 🟦 |
| CNN (convolutional neural networks) with sliding windows (multilayer perceptron) | 🟦 |
| Logistic regression | 🟦 |
| Random forest (regr+cls) | 🟦 |
| Gradient boosting (regr+csl) | 🟦 |
| (tune model parameters / optimize model) | 🟦 |


## Validation

| Tool | Status |
|---|---|
| AUC | 🟩 |
| Plot ROC curve | 🟩 |
| Plot success rate | 🟩 |
| Plot confusion matrix | 🟥 |
| Regression metrics | 🟦 |
| Classification metrics | 🟦 |
| PA plot | 🟩 |
| Uncertainty estimation | 🟦 |
| NN model performance estimation | 🟦 |
| Plot loss function | 🟥  |
| Hyperparameter selection/optimizaton | 🟦 |
