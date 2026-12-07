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