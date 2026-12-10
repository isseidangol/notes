# Satistics

## What is Statistics?
    Statistics is the science of collecting, organizing, summarizing, analyzing and interpreting data in order to draw conclusions from it.
        - It turns raw data into useful information.
        - It is used in almost every field
        - In any data science project, statistics gives us the first level of insight into the data before any model is built.

### Basic Statistics Terms
    - **Population**: the complete set of individuals, objects or event we want to study. It can be finite (all students in a college), or infinite (all possible tosses of a coin).
    - **Sample**: a subset of the population. It should be representative of the population.
    - **Variable**: a characteristics we measure for each member (example: height, or city).
    - **Data point**: the value of the variable for one member. It can be a number, word or a symbol.
    - **Data (dataset) ** : the set of all values colelcted for the variable.
    - **Experiment**: a planned activity whose results give us data.
    - **Parameter**: a number that summarizes the whole population (example: the population mean)
    - **Statistic**: a number that summarizes a sample (example: sample mean)

## Descriptive vs Inferential Statistics

### Descriptive Statistics
    - Organizes and summarizes the data we already have, using number, tables and graphs.
    - Measures of central tendancy: mean, meadian, mode (Central tendancy = a single value that describes the center of the data).
    - Measures of variability: range, variance, standard deviation.
    - It only describes the data in hand; it does not go beyound it.

### Inferential Statistics
    - Uses sample data to draw conclusions (inferences) about the whole population.
    - Uses probability to say how confident we are in the conclusion, through a confidence interval and a margin of error.

| Difference | Descriptive | Inferential |
| Goal | Describe the data we have | Draw conclusions about the population |
| Works on | Sample or population | Sample -> population |
| Tools | Mean, median, SD, Charts | Confidence interval, hypothesis tests |
| Certainity | Exact for the data in hand | Comes with a margin of error|

## Types of Data

### Categoriacal (Qualitative) Data
    Represents groups, labels or categories. Arithmetic such as adding or averaging makes no sense here.

    Example:
        - Car brand: Audi, BMW, Mercedes
        - Blood group: A, B, AB, O
        - Answer to a yes/no question: Yes, No
        - City: Hyderabad, Chennai, Pune

### Numerical (Quantitative) Data
    Represents number that we can do arithmetic calcucations with. It has two sub types:
        - **Discrete**: Data made up of separate, countable values with distinct gap between them.
        - Example: Number of children in a family (0,1,2,3..), number of students in a class, goal scored in a match.

        - **Continous**: Values that are measured so they can take any value within a range (including decimals)
        - Example: height(165.4 cm), weight (62.6kg), time taken to run 100m (12.38s), temperature

## Levels of Measurement
    Level of measurement tell us what we are allowedd to do with a variable. There are four levels, two for each type of data:
        - Qualitative (cateogircal): Nominal and Ordinal
        - Quantitative (numerical): Interval and Ratio

### Nominal
    Categories with no natural order. We can only count them or check if they are equal.
    Example:
        Four seasons(winter, spring, summer, autumn), gender, blood group, color of cars.
    
### Ordinal
    Categories that can be ordered, but the gap between them is not fixed or measureable.
    Example:
        - Meal rating: bad < okay < good < excellent
        - T-shirt size: S < M < L < XL

### Interval
    Numbers with equal gaps between values, but no true zero. Zero doesnt mean "nothing", so ratios are not meaningful.
    Example:
        Temperature in C: the gap between 10C and 20C equals to the gap between 20C and 30C. But 0C does not mean "no temperature", and 20C is not twice as hot as 10C. Calender years are another example.

### Ratio
    Numbers with equal gaps and a true zero. Zero means "none", so ratios make sense.
    Example:
        Height, weight, salary, age, temperature in KelVIN. 

## Descriptive Statistics

    Descriptive statistics is a way of **organizing, summarizing and presenting** data in an informative way. It answers questions like "What is typical?", "How spread out is the data?" and "What shape does the data have?"
    Example:
        A teacher has the marks of 40 students. Descriptive statistics tell her:
            - The class average is 62 (central tendency)
            - Marks range from 25 to 95 (dispersion)
            - Most students scored between 55 and 70, with few very low scores (shape)

### Measures of Central Tendency
    A single value that represents the center of the data. The three very common measures are mean, median and mode.

    - **Mean**: add all values and divide by how many values there are.
    - **Median**: Arrange the data in increasing order,then:
        - if n is **odd**: the median is the middle value.
        - if n is even: the median is the average of the two middle values.

    - **Mode (most frequent value)**:
        - the value that appears the most often.
        - the moe is always an actual data point.
        - It is only measure that works for categorical data
        - Data can have no mode, one mode, or more than one mode.

### Measure of Disperson (Spread)
    Central tendency alone is not enough. Two classes can both average 60, yet one may have marks from 55 to 65 and the other from 10 to 100. Measures of disperson tell us how spread out the data is.

    - **Range**: 
        Range = Maximum value - Minimum value
            - easy to calculate
            - shows the best-case and the worst case values
            - very sensitive to extreme values, because it uses only two points.
    - **Vairance**:
        Variance measeures how far, on average, the data points are from the mean. For each value we find its deviation from the mean, square it, and then average the squared deviations.

    - **Standard Deviation (SD)**:
        - Standard deviation is the square root of the variance.
        - It tells us how concentrated the data is around the mean.
        - It is in the same units as the original data (variance is squared units), which makes it easier to interpret.

        Facts about standard deviation:
            - Small SD: data points are close to the mean (little spread)
            - SD = 0 : no spread at all; every value is the same
            - SD is strongly affected by outliers and skewed data.

### Measures of Dependence
    These measure the relationship between two variables.

#### Covariance
    Covariance shows the direction of the relationship between two variables.
    Positive: both move in the same direction
    Negative: they move in opposite directions
    Near 0 : No linear relationship
    Its values depends on the units, so its size is hard to interpret

#### Correlation (Pearson's orrelation coefficient, r)
    Shows both the direction and the strength of a linear relationship.
    Always between -1 and +1. 
    +1 = perfect positive,
    -1 = Perfect negative,
    0 = no linear relationship

    Example:
        - Hours studied vs marks -> positive correlation (more study, more marks)
        - Speed of a car vs time taken to reach a place -> negative correlation (higher the speed, lower the time t reach a place)
        - religion vs students' marks -> close to zero correlation

#### Multicollinearity
    Multicollinearity is when two or more independent (input) features are strongly related to each other.
    Many machine learning models(such as linear regression) assume that input features are independent of each other, and that only the target variable depends on them. Multicollinearity breaks this assumption and makes the model's coefficients unstable.

    Example:
        Predicting salary (target, dependent variable) from age, experience and tech stack (independent variables).
        As age increases, experience also increases typically (not always but typically). So Age and experience are highly correlated, so they carry almost the same information. This is multicollinearity.

    - Correlation heatmap: 
        A color-coded grid of correlations between every pair of featuers, Dark cells quickly show which features are highly correlated.
    - VIF (Variance Inflation Factor):
        A number for each feature, VIF = 1 means no multicollinearity; VIF above 5(or 10) usually signals a problem/
    - For categorical features, a chi-squared test of independence can check whether two features are related.

### Measures of Shape: Skewness
    Skewness measures the symmetry of a dataset. A perfectly symmetrical dataset has a skewness of 0.

    ![skewness](./images/skewness.png)

    ![skewness types](./images/skewness_types.png)

    - Symmetric (skewness = 0): 
        mean = median = mode.
        Example: heights of adults.

    - Positive/right skew (skewness > 0):
        Long tail on the right,
        mean > median > mode.
        Example: Salaries (most people earn moderate amounts, a few earn alot)

    - Negative/ left skew (skewness < 0):
        Long tail on the left;
        mean < median < mode. 
        Example: marks in a very easy exam (most score high, a few score low)

#### How much skewness is too much ? (rule of thumb)

| Skewness Value | Interpretation |
| Between -0.5 and 0.5 | Fairly symmetrical |
| Between -1 and -0.5, or 0.5 and 1 | Moderately skewed |
| Less than -1 or greater than 1 | Highly skewed |

## Random Variables
    A random variable is a variable whose value is the numberical outcome of a random experiment. It gives a number to each possible outcome.

    Random variables are of two types: discrete (take specific, countable values) and continous (take any values within a range).

### Discrete Random Variable
    Takes only a **countable** number of distinct values (0,1,2,3...)
    Example:
        - Number of heads when a coin is tossed 3 times (0,1,2 or 3)
        - Number shown when a die is rolled (1 to 6)
        - Number of customers entering a shop in an hour
        - Number of defective bulbs in a box of 10.

    The **probability distribution** of a discrete random variable lists every possible value with its probability.
    Example:
        Rolling a die
        X = number shown on a fair die.
        | X | 1 | 2 | 3 | 4 | 5 | 6 |
        |P(X)| 1/6 | 1/6 | 1/6 | 1/6 | 1/6 | 1/6 |

    If X can take k values with probabilities p_1, p_2, ... p_3, then:
        1. Each probability is between 0 and 1: 0 <= p_i <= 1
        2. All probabilities add up to  1: p_1 + p_2 +... +p_k = 1

### Continuous Random Variables
    - Takes an infinite number of possible values within a range. These are usually measurements.
    - Probability is given by the area under a curve over a range, not by single points.
    - The probability of one exact value is 0. For example, P(height = exactly 170.00.. cm) = 0 ,but P(169cm < height < 171cm) has a real value.

    Example:
        Height of a person,
        weight of a parcel,
        time taken to finish an exam,
        amount of sugar in a cup of tea

## Outliers: Detection and Handling
    An outlier is a value that is very different from the rest of the data. Outliers can come from data-entry errors (age = 250) or from genuine rare events (a billionaire in a salary survey). They distort the mean, the standard deviation and many ML models, so we need to detect and handle them.

### Detecting Outliers with the z-score
    The Z-score (standard score) tells us how many standard deviations a data point is away form the mean.
        **z = (x - mean) / sd **

    - z = 0 -> the value is equal to the mean
    - z = +1 -> the value is 1 SD above the mean
    - z = -1 -> the value is 1 SD below the mean
    - Rule: if |z| > 3, the point is usually treated as an outlier.
    - Z-scores are also used to standardize featuers (bring them to mean 0 and SD 1) before training ML models.

    Examples:
        Class marks have mean = 60, and SD = 10.
        - Student A scored 75: z = (75 -60)/10 = 1.5 -> normal
        - Student B scored 95: z = (95 - 60)/10 = 3.5 -> greater than 3, so outlier
        - Student C scored 40: z = (40 - 60)/10 = -2 -> |-2| sd is below the mean, so still normal.

### Detecting Outliers with a Box Plot (IQR Method)
    A box plot shows the data using five numbers: minimum, Q1, median, Q3 and maximum.
    - Q1(first quartile) : 25% of the data lies below it.
    - Q3(third quartile): 75% of the data lies below it.
    - IQR(Interquartile Range) = Q3 - Q1 (the middle 50% of the data)
    - Lower fence = Q1 - 1.5 * IQR; Upper fence = Q3 + 1.5 * IQR.
    - Any point outlist the fences is an outlier.

    ![box plot](./images/box_plot.png)

### Handling Outliers
| Method | What it does | Simple example |
| 1. Remove | Delete the outlier rows, Use only when they are clear errors and few in number. | Age = 250 is a typing mistake, so drop that row |
| 2. Capping (winsorizing) | Replace extreme values with a boundary value (for example, the IQR fence or the 5th/95th percentile) | In the example above, replace 40 with the upper fence 17.5 |
| 3. Log tranformation | Apply log(x) to shrink large values and reduce right skew | Salaries 20k, 30k, 50k, 100k becomes much closer on a log scale |
| 4. Imputation | Replace the outlier (or a missing value) with mean, median, or mode. The median is safest because outliers dont affect it. | Replace 40 with the median 7.5 |
| 5. Binning | Group values into ranges (bins), so an extreme value just falls into the top bin. | Ages 18-25, 26-40, 41-60, 60+ an age of 95 simple goes into 60+ |

## Probability Distribution

### What is a Probability Distribution ?
    A ** Probability Distribution** is a mathematical function that gives the probability of each possible outcome of a random experiment. THe higher the probabiltiy of an outcome. the more likely it is to happen.

    Example:
        Tossing a fair coinhas two equally likely outcomes, heads and tails. P(Heads) = 0.5 and P(Tails) = 0.5. This list of outcomes and probabilites is the coin's probability distribution.

### PMF, PDF

#### Probability Mass Function (PMF)
    PMF is for discrete variables, which gives the probability of each exact value.
    Example:
        For a fair die, P(X=3) = 1/6

#### Probability Density Function (PDF)
    PDF is a curve that describes how the values of a continous random variable are spread. The area under the curve between two points gives the probability of failing in that range. The total area under the curve is always 1.

    Example:
        If exam time follows a PDF, the area under the curve between 50 and 60 minutes gives P(50 < time < 60). The height of the curve at exactly 55 minutes is not a probability by itself.

    ![normal pdf](./images/Normal_PDF.png)

    ![normal cdf](./images/normal_cdf.png)


### Types of probability distributions
| Distribution | Type | Use it when |
| Bernouli | Discrete | One trail with two outcomes (success/ failure) |
| Binomial | Discrete | Number of successes in n repeated trails |
| Uniform | Discrete or continuous | All outcomes are equally likely |
| Poisson | Discrete | Number of events in a fixed time or space |
| Normal(Gaussian) | Continous | Bell-shaped data such as heights or marks |
    
### Bernoulli Distribution
    A discrete distribution for a single trail with only two outcomes: 1(success) with probability p, and 0 (failure) with probability q=1-p where 0 < p < 1.

    ![Bernoulli Distribution](./images/bernoulli_distribution.png)

    Example:
        - Tossing a fair coin once: Heads=1 , Tails=0, with p=q=0.5
        - A player takes one penalty kick. Probability of scoring(1) is p = 0.65, so probability of missing (0) is q=0.35

### Binomial Distribution
    The binomial distribution gives the probability of getting x successes in n independent trails, where each trail is a Bernoulli trail. In other words, it is Bernoulli trail repeated n times.

    **Conditions**:
        - Each trail has exactly two outcomes: success or failure.
        - The number of trails n is fixed.
        - The trails are independent.
        - The probability of success p is the same in every trail.

### Uniform Distribution
    In a uniform distributino, every outcome is equally likely.

    **Discrete uniform**
    Example:
        Rolling a fair 6-sided die: each number 1 to 6 has the same probability, 1/6

    **Continous uniform**
    For a vairable that cant ake any value between a and b with equal chance, the PDF is:
    