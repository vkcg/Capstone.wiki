# Documentation-Initial Draft
## Project Phases
### The Data-Requirement gathering (Data cleaning and Pre-processing / Initial Visualization)
As we must predict whether the customer abandons the cart or not the data is supervised.

If the data is unsupervised, we will have to assign the data a dependent variable saying the customer abandoned the cart or not.
### Model Building - Training phase:
Based on this assumption we are planning to build a prediction model. As we are going to predict the outcome, we will follow a logistic regression technique (supervised technique) 
### Validation phase and evaluation phase:
In this phase, we will validate the model, by passing the inputs with already known outputs. We are planning to use validation techniques like Confusion matrix, ROC curve since we are visualizing this to be a regression problem. So, in all our model should label (classify) the data into an abandoned or unabandoned category.
### Testing phase and Deployment phase: 
For testing phase, we aim to predict for the unknown data (i.e. data without labels).

## Realization of the Phases
* ### For Sample data:
Once we reduce our data to megabytes we can work on the data offline.

**Rstudio – R**

Advantages: 
1. Supports authoring HTML, PDF, Word Documents, Slide Shows.
1. Interactive Graphic environment.
1. Integrated support for Git and subversions.
1. Library- “swirl” provides an interactive learning environment. 
Disadvantage:
1. Low system performance

**Anaconda – Python, R**

Advantages: 
1. Package installation easy.
1. Built-in data analysis packages.
1. Python Version transition is easy
1. iPython notebook

**RapidMiner**

Advantages: 
1. Inbuilt models but allows writing own modules.
1. Strong visualization.
1. More effective Pre-processing tools.
1. Flow programming interface.
Disadvantage:
1. Low system performance

**KNime**

Advantages: 
1. Modules integration has made development agile. 
1. Can easily work with any type of source file.
1. Each node stores the results permanently.

* ### For the entire Dataset:
As the data is in terabytes we would have to store the data in the cloud and perform computations on the data initially. After Data cleaning and pre-processing, we can build the model on our personal computers. 
### Platforms:
**Amazon**

Amazon S3 and Amazon Redshift can be used for machine learning.

Constraints on data access for S3:

12-month free trial.

5GB of Amazon S3 standard storage, 20,000 Get Requests, and 2000 Put Requests.

Constraints on data access for Redshift:

Pay on an Hourly basis depending on the type and number of nodes in the cluster.

After storing data, we can use Databricks to perform computations on the data.

Uploading data on Amazon S3:

Largest object that can be uploaded is 5GB at a time. But individual objects can range from 0 bytes to 5 terabytes. 

Advantages:
1. Offers automatic data preprocessing.
1. Disadvantages:
1. Doesn’t support any unsupervised Machine Learning techniques. 
1. Supervised Techniques limited to Binary classification, Multiclass classification, regression.
1. Automated.

**Amazon SageMaker**

As part of the AWS Free Tier, you can get started with Amazon SageMaker for free. 

For the first two months after sign-up, you are offered a monthly free tier of 250 hours of t2.medium notebook usage for building your models, plus 50 hours of m4.xlarge for training, and 125 hours of m4.xlarge for hosting your machine learning models with Amazon SageMaker.

Notebook : $0.0464/hr

Training : $1.12/hr

Hosting : $0.065/hr

Advantages/Disadvantages:
1. It provides jupyter notebook.
1. Facilitates running self-written methods.
1. Integration with deep learning libraries – TensorFlow, MXNet.

**Microsoft Azure:**

Provides access to the cloud services for 30 days for $200 credit. We must keep checking the credit in the account so that we don’t run out of it.
Advantages:
1. All operations (data exploration, pre-processing, choosing models, validating, modelling results) must be performed manually.
1.  Facilitates deeper understanding and learning.
1. Graphical interface for each step.

**Azure Databricks**

Databricks Community Edition is free and provides unlimited usage. 

Using Databricks individually limits the data that we can upload to 6GB. But the databricks platform can access data from the AWS platform as it is hosted on AWS but charges are not incurred while using Databricks platform.

It looks like a jupyter notebook where we can type in python code, scala code and SQL code. 

**Google Cloud Platform**

Initial 15GB free.

Google pricing:

Training and prediction costs-
(training units * base price / 60) * job duration in minutes
base price = $0.49 per hour

Google Cloud ML Engine is like Amazon’s SageMaker.
Supports TensorFlow.

TensorFlow:

Advantages/ Disadvantages: 

1. learning curve is steep.
1. Designed for Software engineers wanting to transition into Data Science.
1. Doesn’t have a visual interface.
1. Aimed at deep neural network learning tasks.

**RHipe**

Download Cloudera

**Apache Hortonworks**

Opensource Apache Hadoop platform.

Big data analytic solutions for sensor

Open-source framework provided by Ambari.

**Machine learning libraries:**

Sci-kit learn - Google

Tensorflow - Google

Spark MLlib

**Visualization tools:**

Tableau

Weka

GraphLab

| Python  | R |
| ------------- | ------------- |
| steep learning curve at the start. Advanced code learning becomes easy after knowing basics.  | learning curve low and gradual.  |
| if need to be used with web apps.  | allows standalone computing.  |
| can be used as a full-fledged programming language for development purposes.  |  can be used for exploratory work |
| for data analysis. Use NumPy and pandas.  | can be used for basic data analysis. For big data sets, we can use dplyr, data.table packages.  |
| R is slow to provide results.  | Efficient in performance.  |
| More user-friendly Visualization.  | Visualizations are more convoluted.  |
| Finding appropriate packages is a task.  | Data Analysis tools are limited  |
| **Library repository:** PyPi  | **Package repository:** CRAN  |
| **IDEs:** Spyder, IPython Notebook, Rodeo, Anaconda.  | **IDE:** RStudio.  |
| RPy2 allows integration of R packages.  | rPython package allows integration of Python packages.  |
<table>
 <tr>
  <th colspan="2">Python Libraries</th>
 </tr>
 <tr>
  <td>pandas</td>
  <td>data manipulation</td>
 </tr>
 <tr>
  <td>SciPy/ NumPy</td>
  <td>scientific computing</td>
 </tr>
 <tr>
  <td>scikit-learn</td>
  <td>machine learning methods</td>
 </tr>
 <tr>
  <td>matplotlib</td>
  <td>graphics</td>
 </tr>
 <tr>
  <td>statsmodels</td>
  <td>explore data, estimate statistical models, perform statistical tests, unit tests</td>
 </tr>
</table>

<table>
 <tr>
  <th colspan="2">R Packages</th>
 </tr>
 <tr>
  <td>dplyr, plyr,data.table</td>
  <td>manipulate data</td>
 </tr>
 <tr>
  <td>ggvis, lattice, ggplot2</td>
  <td>visualize data</td>
 </tr>
 <tr>
  <td>caret</td>
  <td>machine learning</td>
 </tr>
</table>