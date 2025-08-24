[Ultra Marathon EDA.md](https://github.com/user-attachments/files/21959366/Ultra.Marathon.EDA.md)
```python
# https://www.kaggle.com/datasets/aiaiaidavid/the-big-dataset-of-ultra-marathon-running/discussion/420633
```


```python
# import libraries
```


```python
import pandas as pd
```


```python
import seaborn as sns
```


```python
df = pd.read_csv("TWO_CENTURIES_OF_UM_RACES.csv")
```

    /var/folders/hb/9jmlg8xd6fv65c22sh1tjnyw0000gn/T/ipykernel_52332/2350612576.py:1: DtypeWarning: Columns (11) have mixed types. Specify dtype option on import or set low_memory=False.
      df = pd.read_csv("TWO_CENTURIES_OF_UM_RACES.csv")



```python
# See the data that's been imported
```


```python
df.head(10)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete club</th>
      <th>Athlete country</th>
      <th>Athlete year of birth</th>
      <th>Athlete gender</th>
      <th>Athlete age category</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>4:51:39 h</td>
      <td>Tnfrc</td>
      <td>CHI</td>
      <td>1978.0</td>
      <td>M</td>
      <td>M35</td>
      <td>10.286</td>
      <td>0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>5:15:45 h</td>
      <td>Roberto Echeverría</td>
      <td>CHI</td>
      <td>1981.0</td>
      <td>M</td>
      <td>M35</td>
      <td>9.501</td>
      <td>1</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>5:16:44 h</td>
      <td>Puro Trail Osorno</td>
      <td>CHI</td>
      <td>1987.0</td>
      <td>M</td>
      <td>M23</td>
      <td>9.472</td>
      <td>2</td>
    </tr>
    <tr>
      <th>3</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>5:34:13 h</td>
      <td>Columbia</td>
      <td>ARG</td>
      <td>1976.0</td>
      <td>M</td>
      <td>M40</td>
      <td>8.976</td>
      <td>3</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>5:54:14 h</td>
      <td>Baguales Trail</td>
      <td>CHI</td>
      <td>1992.0</td>
      <td>M</td>
      <td>M23</td>
      <td>8.469</td>
      <td>4</td>
    </tr>
    <tr>
      <th>5</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>6:25:01 h</td>
      <td>NaN</td>
      <td>ARG</td>
      <td>1974.0</td>
      <td>M</td>
      <td>M40</td>
      <td>7.792</td>
      <td>5</td>
    </tr>
    <tr>
      <th>6</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>6:28:00 h</td>
      <td>Los Patagones</td>
      <td>ARG</td>
      <td>1979.0</td>
      <td>F</td>
      <td>W35</td>
      <td>7.732</td>
      <td>6</td>
    </tr>
    <tr>
      <th>7</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>6:32:24 h</td>
      <td>Reaktiva Chile</td>
      <td>CHI</td>
      <td>1967.0</td>
      <td>F</td>
      <td>W50</td>
      <td>7.645</td>
      <td>7</td>
    </tr>
    <tr>
      <th>8</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>6:39:08 h</td>
      <td>Puro Trail Osorno</td>
      <td>CHI</td>
      <td>1985.0</td>
      <td>M</td>
      <td>M23</td>
      <td>7.516</td>
      <td>8</td>
    </tr>
    <tr>
      <th>9</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>6:45:11 h</td>
      <td>Marlene Flores Team</td>
      <td>CHI</td>
      <td>1976.0</td>
      <td>M</td>
      <td>M40</td>
      <td>7.404</td>
      <td>9</td>
    </tr>
  </tbody>
</table>
</div>




```python
df.shape
```




    (7461195, 13)




```python
df.dtypes
```




    Year of event                  int64
    Event dates                   object
    Event name                    object
    Event distance/length         object
    Event number of finishers      int64
    Athlete performance           object
    Athlete club                  object
    Athlete country               object
    Athlete year of birth        float64
    Athlete gender                object
    Athlete age category          object
    Athlete average speed         object
    Athlete ID                     int64
    dtype: object




```python
# Clean up Data
```


```python
# Only want USA Races, 50K or 50 miles, 2020
```


```python
# Step 1: Show 50 mile or 50 kilometers
```


```python
df[df['Event distance/length']== '50k']
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete club</th>
      <th>Athlete country</th>
      <th>Athlete year of birth</th>
      <th>Athlete gender</th>
      <th>Athlete age category</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
    </tr>
  </thead>
  <tbody>
  </tbody>
</table>
</div>




```python
df[df['Event distance/length']== '50km']
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete club</th>
      <th>Athlete country</th>
      <th>Athlete year of birth</th>
      <th>Athlete gender</th>
      <th>Athlete age category</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>4:51:39 h</td>
      <td>Tnfrc</td>
      <td>CHI</td>
      <td>1978.0</td>
      <td>M</td>
      <td>M35</td>
      <td>10.286</td>
      <td>0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>5:15:45 h</td>
      <td>Roberto Echeverría</td>
      <td>CHI</td>
      <td>1981.0</td>
      <td>M</td>
      <td>M35</td>
      <td>9.501</td>
      <td>1</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>5:16:44 h</td>
      <td>Puro Trail Osorno</td>
      <td>CHI</td>
      <td>1987.0</td>
      <td>M</td>
      <td>M23</td>
      <td>9.472</td>
      <td>2</td>
    </tr>
    <tr>
      <th>3</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>5:34:13 h</td>
      <td>Columbia</td>
      <td>ARG</td>
      <td>1976.0</td>
      <td>M</td>
      <td>M40</td>
      <td>8.976</td>
      <td>3</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>5:54:14 h</td>
      <td>Baguales Trail</td>
      <td>CHI</td>
      <td>1992.0</td>
      <td>M</td>
      <td>M23</td>
      <td>8.469</td>
      <td>4</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>7461089</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Centenary Lakes 50 Km Track Run (AUS)</td>
      <td>50km</td>
      <td>6</td>
      <td>4:19:56 h</td>
      <td>*QLD</td>
      <td>AUS</td>
      <td>1956.0</td>
      <td>F</td>
      <td>W35</td>
      <td>11541.0</td>
      <td>1046326</td>
    </tr>
    <tr>
      <th>7461090</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Centenary Lakes 50 Km Track Run (AUS)</td>
      <td>50km</td>
      <td>6</td>
      <td>4:28:57 h</td>
      <td>*QLD</td>
      <td>AUS</td>
      <td>1954.0</td>
      <td>M</td>
      <td>M40</td>
      <td>11154.0</td>
      <td>1070007</td>
    </tr>
    <tr>
      <th>7461091</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Centenary Lakes 50 Km Track Run (AUS)</td>
      <td>50km</td>
      <td>6</td>
      <td>4:46:39 h</td>
      <td>*QLD</td>
      <td>AUS</td>
      <td>1951.0</td>
      <td>M</td>
      <td>M40</td>
      <td>10466.0</td>
      <td>345672</td>
    </tr>
    <tr>
      <th>7461092</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Centenary Lakes 50 Km Track Run (AUS)</td>
      <td>50km</td>
      <td>6</td>
      <td>4:47:39 h</td>
      <td>*QLD</td>
      <td>AUS</td>
      <td>1939.0</td>
      <td>M</td>
      <td>M55</td>
      <td>10429.0</td>
      <td>1082443</td>
    </tr>
    <tr>
      <th>7461093</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Centenary Lakes 50 Km Track Run (AUS)</td>
      <td>50km</td>
      <td>6</td>
      <td>5:58:16 h</td>
      <td>*QLD</td>
      <td>AUS</td>
      <td>1938.0</td>
      <td>F</td>
      <td>W55</td>
      <td>8374.0</td>
      <td>1082581</td>
    </tr>
  </tbody>
</table>
<p>1522609 rows × 13 columns</p>
</div>




```python
df[df['Event distance/length']== '50m']
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete club</th>
      <th>Athlete country</th>
      <th>Athlete year of birth</th>
      <th>Athlete gender</th>
      <th>Athlete age category</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
    </tr>
  </thead>
  <tbody>
  </tbody>
</table>
</div>




```python
df[df['Event distance/length']== '50mi']
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete club</th>
      <th>Athlete country</th>
      <th>Athlete year of birth</th>
      <th>Athlete gender</th>
      <th>Athlete age category</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>55</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Yankee Springs 50 Mile Winter Challenge (USA)</td>
      <td>50mi</td>
      <td>9</td>
      <td>9:53:05 h</td>
      <td>*Middleville, MI</td>
      <td>USA</td>
      <td>1983.0</td>
      <td>M</td>
      <td>M23</td>
      <td>8.141</td>
      <td>55</td>
    </tr>
    <tr>
      <th>56</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Yankee Springs 50 Mile Winter Challenge (USA)</td>
      <td>50mi</td>
      <td>9</td>
      <td>11:09:35 h</td>
      <td>*Waterloo, ON</td>
      <td>CAN</td>
      <td>1977.0</td>
      <td>F</td>
      <td>W40</td>
      <td>7.211</td>
      <td>56</td>
    </tr>
    <tr>
      <th>57</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Yankee Springs 50 Mile Winter Challenge (USA)</td>
      <td>50mi</td>
      <td>9</td>
      <td>11:33:00 h</td>
      <td>*Kitchener, ON</td>
      <td>CAN</td>
      <td>1976.0</td>
      <td>M</td>
      <td>M40</td>
      <td>6.967</td>
      <td>57</td>
    </tr>
    <tr>
      <th>58</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Yankee Springs 50 Mile Winter Challenge (USA)</td>
      <td>50mi</td>
      <td>9</td>
      <td>11:38:17 h</td>
      <td>*Utica, MI</td>
      <td>USA</td>
      <td>1986.0</td>
      <td>M</td>
      <td>M23</td>
      <td>6.914</td>
      <td>58</td>
    </tr>
    <tr>
      <th>59</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Yankee Springs 50 Mile Winter Challenge (USA)</td>
      <td>50mi</td>
      <td>9</td>
      <td>11:56:35 h</td>
      <td>*Grass Lake, MI</td>
      <td>USA</td>
      <td>1988.0</td>
      <td>M</td>
      <td>M23</td>
      <td>6.738</td>
      <td>59</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>7461181</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>11:59:37 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1941.0</td>
      <td>M</td>
      <td>M50</td>
      <td>6709.0</td>
      <td>1045603</td>
    </tr>
    <tr>
      <th>7461182</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:01:41 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1932.0</td>
      <td>M</td>
      <td>M60</td>
      <td>6690.0</td>
      <td>1070463</td>
    </tr>
    <tr>
      <th>7461183</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:03:26 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1934.0</td>
      <td>F</td>
      <td>W60</td>
      <td>6674.0</td>
      <td>416139</td>
    </tr>
    <tr>
      <th>7461184</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:03:26 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1951.0</td>
      <td>F</td>
      <td>W40</td>
      <td>6674.0</td>
      <td>1098098</td>
    </tr>
    <tr>
      <th>7461185</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:05:59 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1947.0</td>
      <td>F</td>
      <td>W45</td>
      <td>6650.0</td>
      <td>1626367</td>
    </tr>
  </tbody>
</table>
<p>352181 rows × 13 columns</p>
</div>




```python
# Kilometers are in the unit km and Miles are in the unit mi
```


```python
# Combine 50km/50mi with isin
```


```python
df[df['Event distance/length'].isin(['50km','50mi'])]
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete club</th>
      <th>Athlete country</th>
      <th>Athlete year of birth</th>
      <th>Athlete gender</th>
      <th>Athlete age category</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>4:51:39 h</td>
      <td>Tnfrc</td>
      <td>CHI</td>
      <td>1978.0</td>
      <td>M</td>
      <td>M35</td>
      <td>10.286</td>
      <td>0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>5:15:45 h</td>
      <td>Roberto Echeverría</td>
      <td>CHI</td>
      <td>1981.0</td>
      <td>M</td>
      <td>M35</td>
      <td>9.501</td>
      <td>1</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>5:16:44 h</td>
      <td>Puro Trail Osorno</td>
      <td>CHI</td>
      <td>1987.0</td>
      <td>M</td>
      <td>M23</td>
      <td>9.472</td>
      <td>2</td>
    </tr>
    <tr>
      <th>3</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>5:34:13 h</td>
      <td>Columbia</td>
      <td>ARG</td>
      <td>1976.0</td>
      <td>M</td>
      <td>M40</td>
      <td>8.976</td>
      <td>3</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Selva Costera (CHI)</td>
      <td>50km</td>
      <td>22</td>
      <td>5:54:14 h</td>
      <td>Baguales Trail</td>
      <td>CHI</td>
      <td>1992.0</td>
      <td>M</td>
      <td>M23</td>
      <td>8.469</td>
      <td>4</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>7461181</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>11:59:37 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1941.0</td>
      <td>M</td>
      <td>M50</td>
      <td>6709.0</td>
      <td>1045603</td>
    </tr>
    <tr>
      <th>7461182</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:01:41 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1932.0</td>
      <td>M</td>
      <td>M60</td>
      <td>6690.0</td>
      <td>1070463</td>
    </tr>
    <tr>
      <th>7461183</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:03:26 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1934.0</td>
      <td>F</td>
      <td>W60</td>
      <td>6674.0</td>
      <td>416139</td>
    </tr>
    <tr>
      <th>7461184</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:03:26 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1951.0</td>
      <td>F</td>
      <td>W40</td>
      <td>6674.0</td>
      <td>1098098</td>
    </tr>
    <tr>
      <th>7461185</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:05:59 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1947.0</td>
      <td>F</td>
      <td>W45</td>
      <td>6650.0</td>
      <td>1626367</td>
    </tr>
  </tbody>
</table>
<p>1874790 rows × 13 columns</p>
</div>




```python
# Add in 2020 races only
```


```python
df[(df['Event distance/length'].isin(['50km','50mi'])) & (df['Year of event'] == 2020)]
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete club</th>
      <th>Athlete country</th>
      <th>Athlete year of birth</th>
      <th>Athlete gender</th>
      <th>Athlete age category</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2538571</th>
      <td>2020</td>
      <td>07.-09.02.2020</td>
      <td>Taipei 48hr Ultra Marathon - 50mi (TPE)</td>
      <td>50mi</td>
      <td>38</td>
      <td>7:34:19 h</td>
      <td>日本隊</td>
      <td>JPN</td>
      <td>1965.0</td>
      <td>M</td>
      <td>M50</td>
      <td>10.627</td>
      <td>53107</td>
    </tr>
    <tr>
      <th>2538572</th>
      <td>2020</td>
      <td>07.-09.02.2020</td>
      <td>Taipei 48hr Ultra Marathon - 50mi (TPE)</td>
      <td>50mi</td>
      <td>38</td>
      <td>7:43:50 h</td>
      <td>NaN</td>
      <td>AUS</td>
      <td>1974.0</td>
      <td>M</td>
      <td>M45</td>
      <td>10.409</td>
      <td>8785</td>
    </tr>
    <tr>
      <th>2538573</th>
      <td>2020</td>
      <td>07.-09.02.2020</td>
      <td>Taipei 48hr Ultra Marathon - 50mi (TPE)</td>
      <td>50mi</td>
      <td>38</td>
      <td>8:04:40 h</td>
      <td>NaN</td>
      <td>TPE</td>
      <td>1976.0</td>
      <td>M</td>
      <td>M40</td>
      <td>9.962</td>
      <td>4502</td>
    </tr>
    <tr>
      <th>2538574</th>
      <td>2020</td>
      <td>07.-09.02.2020</td>
      <td>Taipei 48hr Ultra Marathon - 50mi (TPE)</td>
      <td>50mi</td>
      <td>38</td>
      <td>8:30:49 h</td>
      <td>台灣大腳ㄚ長跑協會</td>
      <td>TPE</td>
      <td>1969.0</td>
      <td>F</td>
      <td>W50</td>
      <td>9.452</td>
      <td>63964</td>
    </tr>
    <tr>
      <th>2538575</th>
      <td>2020</td>
      <td>07.-09.02.2020</td>
      <td>Taipei 48hr Ultra Marathon - 50mi (TPE)</td>
      <td>50mi</td>
      <td>38</td>
      <td>8:34:47 h</td>
      <td>NaN</td>
      <td>TPE</td>
      <td>1964.0</td>
      <td>M</td>
      <td>M55</td>
      <td>9.379</td>
      <td>4485</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>2762404</th>
      <td>2020</td>
      <td>03.10.2020</td>
      <td>Bison Ultra-Trail 50 (POL)</td>
      <td>50km</td>
      <td>271</td>
      <td>7:36:25 h</td>
      <td>AKS Polonia Warszawa</td>
      <td>POL</td>
      <td>1981.0</td>
      <td>F</td>
      <td>W35</td>
      <td>6.573</td>
      <td>860743</td>
    </tr>
    <tr>
      <th>2762405</th>
      <td>2020</td>
      <td>03.10.2020</td>
      <td>Bison Ultra-Trail 50 (POL)</td>
      <td>50km</td>
      <td>271</td>
      <td>7:36:27 h</td>
      <td>*Warszawa</td>
      <td>POL</td>
      <td>1970.0</td>
      <td>F</td>
      <td>W45</td>
      <td>6.572</td>
      <td>860744</td>
    </tr>
    <tr>
      <th>2762406</th>
      <td>2020</td>
      <td>03.10.2020</td>
      <td>Bison Ultra-Trail 50 (POL)</td>
      <td>50km</td>
      <td>271</td>
      <td>7:44:18 h</td>
      <td>Outdoor Training</td>
      <td>POL</td>
      <td>1993.0</td>
      <td>F</td>
      <td>W23</td>
      <td>6.461</td>
      <td>860745</td>
    </tr>
    <tr>
      <th>2762407</th>
      <td>2020</td>
      <td>03.10.2020</td>
      <td>Bison Ultra-Trail 50 (POL)</td>
      <td>50km</td>
      <td>271</td>
      <td>8:04:50 h</td>
      <td>PH Bysewo Gdańsk</td>
      <td>POL</td>
      <td>1976.0</td>
      <td>M</td>
      <td>M40</td>
      <td>6.188</td>
      <td>798409</td>
    </tr>
    <tr>
      <th>2762408</th>
      <td>2020</td>
      <td>03.10.2020</td>
      <td>Bison Ultra-Trail 50 (POL)</td>
      <td>50km</td>
      <td>271</td>
      <td>8:11:43 h</td>
      <td>*Nowe Aleksandrowo</td>
      <td>POL</td>
      <td>1961.0</td>
      <td>M</td>
      <td>M55</td>
      <td>6.101</td>
      <td>860746</td>
    </tr>
  </tbody>
</table>
<p>63489 rows × 13 columns</p>
</div>




```python
# Check US Country format (USA, US, or United States)
```


```python
df[df['Athlete country']== 'USA']
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete club</th>
      <th>Athlete country</th>
      <th>Athlete year of birth</th>
      <th>Athlete gender</th>
      <th>Athlete age category</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>55</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Yankee Springs 50 Mile Winter Challenge (USA)</td>
      <td>50mi</td>
      <td>9</td>
      <td>9:53:05 h</td>
      <td>*Middleville, MI</td>
      <td>USA</td>
      <td>1983.0</td>
      <td>M</td>
      <td>M23</td>
      <td>8.141</td>
      <td>55</td>
    </tr>
    <tr>
      <th>58</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Yankee Springs 50 Mile Winter Challenge (USA)</td>
      <td>50mi</td>
      <td>9</td>
      <td>11:38:17 h</td>
      <td>*Utica, MI</td>
      <td>USA</td>
      <td>1986.0</td>
      <td>M</td>
      <td>M23</td>
      <td>6.914</td>
      <td>58</td>
    </tr>
    <tr>
      <th>59</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Yankee Springs 50 Mile Winter Challenge (USA)</td>
      <td>50mi</td>
      <td>9</td>
      <td>11:56:35 h</td>
      <td>*Grass Lake, MI</td>
      <td>USA</td>
      <td>1988.0</td>
      <td>M</td>
      <td>M23</td>
      <td>6.738</td>
      <td>59</td>
    </tr>
    <tr>
      <th>60</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Yankee Springs 50 Mile Winter Challenge (USA)</td>
      <td>50mi</td>
      <td>9</td>
      <td>12:32:16 h</td>
      <td>*Olaton, KY</td>
      <td>USA</td>
      <td>1995.0</td>
      <td>M</td>
      <td>MU23</td>
      <td>6.418</td>
      <td>60</td>
    </tr>
    <tr>
      <th>61</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Yankee Springs 50 Mile Winter Challenge (USA)</td>
      <td>50mi</td>
      <td>9</td>
      <td>12:39:36 h</td>
      <td>*Wyoming, MI</td>
      <td>USA</td>
      <td>1979.0</td>
      <td>M</td>
      <td>M35</td>
      <td>6.356</td>
      <td>61</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>7461181</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>11:59:37 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1941.0</td>
      <td>M</td>
      <td>M50</td>
      <td>6709.0</td>
      <td>1045603</td>
    </tr>
    <tr>
      <th>7461182</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:01:41 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1932.0</td>
      <td>M</td>
      <td>M60</td>
      <td>6690.0</td>
      <td>1070463</td>
    </tr>
    <tr>
      <th>7461183</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:03:26 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1934.0</td>
      <td>F</td>
      <td>W60</td>
      <td>6674.0</td>
      <td>416139</td>
    </tr>
    <tr>
      <th>7461184</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:03:26 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1951.0</td>
      <td>F</td>
      <td>W40</td>
      <td>6674.0</td>
      <td>1098098</td>
    </tr>
    <tr>
      <th>7461185</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:05:59 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1947.0</td>
      <td>F</td>
      <td>W45</td>
      <td>6650.0</td>
      <td>1626367</td>
    </tr>
  </tbody>
</table>
<p>1389960 rows × 13 columns</p>
</div>




```python
#Checking to see if the country in Event Name matches the Athelete Country field
## The Athlete country is the country where the Athelete is from, not the race country so we need to extract the country of the race from the Event name field.
```


```python
df[df['Event name'].str.split('(').str.get(1).str.split(')').str.get(0) == 'USA']
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete club</th>
      <th>Athlete country</th>
      <th>Athlete year of birth</th>
      <th>Athlete gender</th>
      <th>Athlete age category</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>55</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Yankee Springs 50 Mile Winter Challenge (USA)</td>
      <td>50mi</td>
      <td>9</td>
      <td>9:53:05 h</td>
      <td>*Middleville, MI</td>
      <td>USA</td>
      <td>1983.0</td>
      <td>M</td>
      <td>M23</td>
      <td>8.141</td>
      <td>55</td>
    </tr>
    <tr>
      <th>56</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Yankee Springs 50 Mile Winter Challenge (USA)</td>
      <td>50mi</td>
      <td>9</td>
      <td>11:09:35 h</td>
      <td>*Waterloo, ON</td>
      <td>CAN</td>
      <td>1977.0</td>
      <td>F</td>
      <td>W40</td>
      <td>7.211</td>
      <td>56</td>
    </tr>
    <tr>
      <th>57</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Yankee Springs 50 Mile Winter Challenge (USA)</td>
      <td>50mi</td>
      <td>9</td>
      <td>11:33:00 h</td>
      <td>*Kitchener, ON</td>
      <td>CAN</td>
      <td>1976.0</td>
      <td>M</td>
      <td>M40</td>
      <td>6.967</td>
      <td>57</td>
    </tr>
    <tr>
      <th>58</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Yankee Springs 50 Mile Winter Challenge (USA)</td>
      <td>50mi</td>
      <td>9</td>
      <td>11:38:17 h</td>
      <td>*Utica, MI</td>
      <td>USA</td>
      <td>1986.0</td>
      <td>M</td>
      <td>M23</td>
      <td>6.914</td>
      <td>58</td>
    </tr>
    <tr>
      <th>59</th>
      <td>2018</td>
      <td>06.01.2018</td>
      <td>Yankee Springs 50 Mile Winter Challenge (USA)</td>
      <td>50mi</td>
      <td>9</td>
      <td>11:56:35 h</td>
      <td>*Grass Lake, MI</td>
      <td>USA</td>
      <td>1988.0</td>
      <td>M</td>
      <td>M23</td>
      <td>6.738</td>
      <td>59</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>7461181</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>11:59:37 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1941.0</td>
      <td>M</td>
      <td>M50</td>
      <td>6709.0</td>
      <td>1045603</td>
    </tr>
    <tr>
      <th>7461182</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:01:41 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1932.0</td>
      <td>M</td>
      <td>M60</td>
      <td>6690.0</td>
      <td>1070463</td>
    </tr>
    <tr>
      <th>7461183</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:03:26 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1934.0</td>
      <td>F</td>
      <td>W60</td>
      <td>6674.0</td>
      <td>416139</td>
    </tr>
    <tr>
      <th>7461184</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:03:26 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1951.0</td>
      <td>F</td>
      <td>W40</td>
      <td>6674.0</td>
      <td>1098098</td>
    </tr>
    <tr>
      <th>7461185</th>
      <td>1995</td>
      <td>07.01.1995</td>
      <td>Avalon Benefit 50-Mile Run (USA)</td>
      <td>50mi</td>
      <td>92</td>
      <td>12:05:59 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1947.0</td>
      <td>F</td>
      <td>W45</td>
      <td>6650.0</td>
      <td>1626367</td>
    </tr>
  </tbody>
</table>
<p>1398540 rows × 13 columns</p>
</div>




```python
# Combine all filters together
```


```python
df[(df['Event distance/length'].isin(['50km','50mi'])) & (df['Year of event'] == 2020) & (df['Event name'].str.split('(').str.get(1).str.split(')').str.get(0) == 'USA')]
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete club</th>
      <th>Athlete country</th>
      <th>Athlete year of birth</th>
      <th>Athlete gender</th>
      <th>Athlete age category</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2539945</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition (USA)</td>
      <td>50km</td>
      <td>20</td>
      <td>3:17:55 h</td>
      <td>*Normandy Park, WA</td>
      <td>USA</td>
      <td>1991.0</td>
      <td>M</td>
      <td>M23</td>
      <td>15.158</td>
      <td>71287</td>
    </tr>
    <tr>
      <th>2539946</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition (USA)</td>
      <td>50km</td>
      <td>20</td>
      <td>4:02:32 h</td>
      <td>*Gold Bar, WA</td>
      <td>USA</td>
      <td>1981.0</td>
      <td>M</td>
      <td>M35</td>
      <td>12.369</td>
      <td>629508</td>
    </tr>
    <tr>
      <th>2539947</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition (USA)</td>
      <td>50km</td>
      <td>20</td>
      <td>4:07:57 h</td>
      <td>*Vashon, WA</td>
      <td>USA</td>
      <td>1999.0</td>
      <td>M</td>
      <td>MU23</td>
      <td>12.099</td>
      <td>64838</td>
    </tr>
    <tr>
      <th>2539948</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition (USA)</td>
      <td>50km</td>
      <td>20</td>
      <td>4:22:02 h</td>
      <td>*Gig Harbor, WA</td>
      <td>USA</td>
      <td>1983.0</td>
      <td>M</td>
      <td>M35</td>
      <td>11.449</td>
      <td>704450</td>
    </tr>
    <tr>
      <th>2539949</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition (USA)</td>
      <td>50km</td>
      <td>20</td>
      <td>4:27:34 h</td>
      <td>*Bainbridge Island, WA</td>
      <td>USA</td>
      <td>1977.0</td>
      <td>M</td>
      <td>M40</td>
      <td>11.212</td>
      <td>810281</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>2760957</th>
      <td>2020</td>
      <td>03.10.2020</td>
      <td>Yankee Springs Fall Trail Run Festival (USA)</td>
      <td>50km</td>
      <td>30</td>
      <td>7:07:48 h</td>
      <td>*East Lansing, MI</td>
      <td>USA</td>
      <td>1958.0</td>
      <td>F</td>
      <td>W60</td>
      <td>7.013</td>
      <td>816361</td>
    </tr>
    <tr>
      <th>2760958</th>
      <td>2020</td>
      <td>03.10.2020</td>
      <td>Yankee Springs Fall Trail Run Festival (USA)</td>
      <td>50km</td>
      <td>30</td>
      <td>7:27:22 h</td>
      <td>*Traverse City, MI</td>
      <td>USA</td>
      <td>1977.0</td>
      <td>F</td>
      <td>W40</td>
      <td>6.706</td>
      <td>326469</td>
    </tr>
    <tr>
      <th>2760959</th>
      <td>2020</td>
      <td>03.10.2020</td>
      <td>Yankee Springs Fall Trail Run Festival (USA)</td>
      <td>50km</td>
      <td>30</td>
      <td>7:27:24 h</td>
      <td>*Traverse City, MI</td>
      <td>USA</td>
      <td>1962.0</td>
      <td>F</td>
      <td>W55</td>
      <td>6.705</td>
      <td>372174</td>
    </tr>
    <tr>
      <th>2760960</th>
      <td>2020</td>
      <td>03.10.2020</td>
      <td>Yankee Springs Fall Trail Run Festival (USA)</td>
      <td>50km</td>
      <td>30</td>
      <td>7:38:30 h</td>
      <td>*Mason, MI</td>
      <td>USA</td>
      <td>1981.0</td>
      <td>F</td>
      <td>W35</td>
      <td>6.543</td>
      <td>860349</td>
    </tr>
    <tr>
      <th>2760961</th>
      <td>2020</td>
      <td>03.10.2020</td>
      <td>Yankee Springs Fall Trail Run Festival (USA)</td>
      <td>50km</td>
      <td>30</td>
      <td>7:59:53 h</td>
      <td>NaN</td>
      <td>USA</td>
      <td>1980.0</td>
      <td>M</td>
      <td>M35</td>
      <td>6.252</td>
      <td>770097</td>
    </tr>
  </tbody>
</table>
<p>26090 rows × 13 columns</p>
</div>




```python
df2 = df[(df['Event distance/length'].isin(['50km','50mi'])) & (df['Year of event'] == 2020) & (df['Event name'].str.split('(').str.get(1).str.split(')').str.get(0) == 'USA')]
```


```python
df2.head(10)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete club</th>
      <th>Athlete country</th>
      <th>Athlete year of birth</th>
      <th>Athlete gender</th>
      <th>Athlete age category</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2539945</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition (USA)</td>
      <td>50km</td>
      <td>20</td>
      <td>3:17:55 h</td>
      <td>*Normandy Park, WA</td>
      <td>USA</td>
      <td>1991.0</td>
      <td>M</td>
      <td>M23</td>
      <td>15.158</td>
      <td>71287</td>
    </tr>
    <tr>
      <th>2539946</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition (USA)</td>
      <td>50km</td>
      <td>20</td>
      <td>4:02:32 h</td>
      <td>*Gold Bar, WA</td>
      <td>USA</td>
      <td>1981.0</td>
      <td>M</td>
      <td>M35</td>
      <td>12.369</td>
      <td>629508</td>
    </tr>
    <tr>
      <th>2539947</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition (USA)</td>
      <td>50km</td>
      <td>20</td>
      <td>4:07:57 h</td>
      <td>*Vashon, WA</td>
      <td>USA</td>
      <td>1999.0</td>
      <td>M</td>
      <td>MU23</td>
      <td>12.099</td>
      <td>64838</td>
    </tr>
    <tr>
      <th>2539948</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition (USA)</td>
      <td>50km</td>
      <td>20</td>
      <td>4:22:02 h</td>
      <td>*Gig Harbor, WA</td>
      <td>USA</td>
      <td>1983.0</td>
      <td>M</td>
      <td>M35</td>
      <td>11.449</td>
      <td>704450</td>
    </tr>
    <tr>
      <th>2539949</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition (USA)</td>
      <td>50km</td>
      <td>20</td>
      <td>4:27:34 h</td>
      <td>*Bainbridge Island, WA</td>
      <td>USA</td>
      <td>1977.0</td>
      <td>M</td>
      <td>M40</td>
      <td>11.212</td>
      <td>810281</td>
    </tr>
    <tr>
      <th>2539950</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition (USA)</td>
      <td>50km</td>
      <td>20</td>
      <td>4:42:06 h</td>
      <td>*Seattle, WA</td>
      <td>USA</td>
      <td>1985.0</td>
      <td>F</td>
      <td>W23</td>
      <td>10.635</td>
      <td>810282</td>
    </tr>
    <tr>
      <th>2539951</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition (USA)</td>
      <td>50km</td>
      <td>20</td>
      <td>4:49:20 h</td>
      <td>*Camano Island, WA</td>
      <td>USA</td>
      <td>1961.0</td>
      <td>M</td>
      <td>M55</td>
      <td>10.369</td>
      <td>11739</td>
    </tr>
    <tr>
      <th>2539952</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition (USA)</td>
      <td>50km</td>
      <td>20</td>
      <td>4:49:50 h</td>
      <td>*Clinton, WA</td>
      <td>USA</td>
      <td>1970.0</td>
      <td>M</td>
      <td>M45</td>
      <td>10.351</td>
      <td>80394</td>
    </tr>
    <tr>
      <th>2539953</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition (USA)</td>
      <td>50km</td>
      <td>20</td>
      <td>4:51:00 h</td>
      <td>*Seattle, WA</td>
      <td>USA</td>
      <td>1975.0</td>
      <td>F</td>
      <td>W40</td>
      <td>10.309</td>
      <td>140909</td>
    </tr>
    <tr>
      <th>2539954</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition (USA)</td>
      <td>50km</td>
      <td>20</td>
      <td>5:02:35 h</td>
      <td>*Sammamish, WA</td>
      <td>USA</td>
      <td>1979.0</td>
      <td>M</td>
      <td>M40</td>
      <td>9.915</td>
      <td>753889</td>
    </tr>
  </tbody>
</table>
</div>




```python
df2.shape
```




    (26090, 13)




```python
# Remove USA from Event name
```


```python
df2['Event name'].str.split('(').str.get(0)
```




    2539945    West Seattle Beach Run - Winter Edition 
    2539946    West Seattle Beach Run - Winter Edition 
    2539947    West Seattle Beach Run - Winter Edition 
    2539948    West Seattle Beach Run - Winter Edition 
    2539949    West Seattle Beach Run - Winter Edition 
                                 ...                   
    2760957     Yankee Springs Fall Trail Run Festival 
    2760958     Yankee Springs Fall Trail Run Festival 
    2760959     Yankee Springs Fall Trail Run Festival 
    2760960     Yankee Springs Fall Trail Run Festival 
    2760961     Yankee Springs Fall Trail Run Festival 
    Name: Event name, Length: 26090, dtype: object




```python
df2['Event name'] = df2['Event name'].str.split('(').str.get(0)
```

    /var/folders/hb/9jmlg8xd6fv65c22sh1tjnyw0000gn/T/ipykernel_52332/3473829760.py:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      df2['Event name'] = df2['Event name'].str.split('(').str.get(0)



```python
df2.head(10)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete club</th>
      <th>Athlete country</th>
      <th>Athlete year of birth</th>
      <th>Athlete gender</th>
      <th>Athlete age category</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2539945</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>3:17:55 h</td>
      <td>*Normandy Park, WA</td>
      <td>USA</td>
      <td>1991.0</td>
      <td>M</td>
      <td>M23</td>
      <td>15.158</td>
      <td>71287</td>
    </tr>
    <tr>
      <th>2539946</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:02:32 h</td>
      <td>*Gold Bar, WA</td>
      <td>USA</td>
      <td>1981.0</td>
      <td>M</td>
      <td>M35</td>
      <td>12.369</td>
      <td>629508</td>
    </tr>
    <tr>
      <th>2539947</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:07:57 h</td>
      <td>*Vashon, WA</td>
      <td>USA</td>
      <td>1999.0</td>
      <td>M</td>
      <td>MU23</td>
      <td>12.099</td>
      <td>64838</td>
    </tr>
    <tr>
      <th>2539948</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:22:02 h</td>
      <td>*Gig Harbor, WA</td>
      <td>USA</td>
      <td>1983.0</td>
      <td>M</td>
      <td>M35</td>
      <td>11.449</td>
      <td>704450</td>
    </tr>
    <tr>
      <th>2539949</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:27:34 h</td>
      <td>*Bainbridge Island, WA</td>
      <td>USA</td>
      <td>1977.0</td>
      <td>M</td>
      <td>M40</td>
      <td>11.212</td>
      <td>810281</td>
    </tr>
    <tr>
      <th>2539950</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:42:06 h</td>
      <td>*Seattle, WA</td>
      <td>USA</td>
      <td>1985.0</td>
      <td>F</td>
      <td>W23</td>
      <td>10.635</td>
      <td>810282</td>
    </tr>
    <tr>
      <th>2539951</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:49:20 h</td>
      <td>*Camano Island, WA</td>
      <td>USA</td>
      <td>1961.0</td>
      <td>M</td>
      <td>M55</td>
      <td>10.369</td>
      <td>11739</td>
    </tr>
    <tr>
      <th>2539952</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:49:50 h</td>
      <td>*Clinton, WA</td>
      <td>USA</td>
      <td>1970.0</td>
      <td>M</td>
      <td>M45</td>
      <td>10.351</td>
      <td>80394</td>
    </tr>
    <tr>
      <th>2539953</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:51:00 h</td>
      <td>*Seattle, WA</td>
      <td>USA</td>
      <td>1975.0</td>
      <td>F</td>
      <td>W40</td>
      <td>10.309</td>
      <td>140909</td>
    </tr>
    <tr>
      <th>2539954</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>5:02:35 h</td>
      <td>*Sammamish, WA</td>
      <td>USA</td>
      <td>1979.0</td>
      <td>M</td>
      <td>M40</td>
      <td>9.915</td>
      <td>753889</td>
    </tr>
  </tbody>
</table>
</div>




```python
# Clean up athlete age (the athlete age category is a groupings of ages, not actual age)
```


```python
df2['athlete_age'] = 2020 - df2['Athlete year of birth']
```

    /var/folders/hb/9jmlg8xd6fv65c22sh1tjnyw0000gn/T/ipykernel_52332/3897931444.py:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      df2['athlete_age'] = 2020 - df2['Athlete year of birth']



```python
# Remove h from athlete performance
```


```python
df2.head(10)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete club</th>
      <th>Athlete country</th>
      <th>Athlete year of birth</th>
      <th>Athlete gender</th>
      <th>Athlete age category</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
      <th>athlete_age</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2539945</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>3:17:55 h</td>
      <td>*Normandy Park, WA</td>
      <td>USA</td>
      <td>1991.0</td>
      <td>M</td>
      <td>M23</td>
      <td>15.158</td>
      <td>71287</td>
      <td>29.0</td>
    </tr>
    <tr>
      <th>2539946</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:02:32 h</td>
      <td>*Gold Bar, WA</td>
      <td>USA</td>
      <td>1981.0</td>
      <td>M</td>
      <td>M35</td>
      <td>12.369</td>
      <td>629508</td>
      <td>39.0</td>
    </tr>
    <tr>
      <th>2539947</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:07:57 h</td>
      <td>*Vashon, WA</td>
      <td>USA</td>
      <td>1999.0</td>
      <td>M</td>
      <td>MU23</td>
      <td>12.099</td>
      <td>64838</td>
      <td>21.0</td>
    </tr>
    <tr>
      <th>2539948</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:22:02 h</td>
      <td>*Gig Harbor, WA</td>
      <td>USA</td>
      <td>1983.0</td>
      <td>M</td>
      <td>M35</td>
      <td>11.449</td>
      <td>704450</td>
      <td>37.0</td>
    </tr>
    <tr>
      <th>2539949</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:27:34 h</td>
      <td>*Bainbridge Island, WA</td>
      <td>USA</td>
      <td>1977.0</td>
      <td>M</td>
      <td>M40</td>
      <td>11.212</td>
      <td>810281</td>
      <td>43.0</td>
    </tr>
    <tr>
      <th>2539950</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:42:06 h</td>
      <td>*Seattle, WA</td>
      <td>USA</td>
      <td>1985.0</td>
      <td>F</td>
      <td>W23</td>
      <td>10.635</td>
      <td>810282</td>
      <td>35.0</td>
    </tr>
    <tr>
      <th>2539951</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:49:20 h</td>
      <td>*Camano Island, WA</td>
      <td>USA</td>
      <td>1961.0</td>
      <td>M</td>
      <td>M55</td>
      <td>10.369</td>
      <td>11739</td>
      <td>59.0</td>
    </tr>
    <tr>
      <th>2539952</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:49:50 h</td>
      <td>*Clinton, WA</td>
      <td>USA</td>
      <td>1970.0</td>
      <td>M</td>
      <td>M45</td>
      <td>10.351</td>
      <td>80394</td>
      <td>50.0</td>
    </tr>
    <tr>
      <th>2539953</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:51:00 h</td>
      <td>*Seattle, WA</td>
      <td>USA</td>
      <td>1975.0</td>
      <td>F</td>
      <td>W40</td>
      <td>10.309</td>
      <td>140909</td>
      <td>45.0</td>
    </tr>
    <tr>
      <th>2539954</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>5:02:35 h</td>
      <td>*Sammamish, WA</td>
      <td>USA</td>
      <td>1979.0</td>
      <td>M</td>
      <td>M40</td>
      <td>9.915</td>
      <td>753889</td>
      <td>41.0</td>
    </tr>
  </tbody>
</table>
</div>




```python
df2['Athlete performance'] = df2['Athlete performance'].str.split(' ').str.get(0)
```

    /var/folders/hb/9jmlg8xd6fv65c22sh1tjnyw0000gn/T/ipykernel_52332/2477507555.py:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      df2['Athlete performance'] = df2['Athlete performance'].str.split(' ').str.get(0)



```python
df2.head(10)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete club</th>
      <th>Athlete country</th>
      <th>Athlete year of birth</th>
      <th>Athlete gender</th>
      <th>Athlete age category</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
      <th>athlete_age</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2539945</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>3:17:55</td>
      <td>*Normandy Park, WA</td>
      <td>USA</td>
      <td>1991.0</td>
      <td>M</td>
      <td>M23</td>
      <td>15.158</td>
      <td>71287</td>
      <td>29.0</td>
    </tr>
    <tr>
      <th>2539946</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:02:32</td>
      <td>*Gold Bar, WA</td>
      <td>USA</td>
      <td>1981.0</td>
      <td>M</td>
      <td>M35</td>
      <td>12.369</td>
      <td>629508</td>
      <td>39.0</td>
    </tr>
    <tr>
      <th>2539947</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:07:57</td>
      <td>*Vashon, WA</td>
      <td>USA</td>
      <td>1999.0</td>
      <td>M</td>
      <td>MU23</td>
      <td>12.099</td>
      <td>64838</td>
      <td>21.0</td>
    </tr>
    <tr>
      <th>2539948</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:22:02</td>
      <td>*Gig Harbor, WA</td>
      <td>USA</td>
      <td>1983.0</td>
      <td>M</td>
      <td>M35</td>
      <td>11.449</td>
      <td>704450</td>
      <td>37.0</td>
    </tr>
    <tr>
      <th>2539949</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:27:34</td>
      <td>*Bainbridge Island, WA</td>
      <td>USA</td>
      <td>1977.0</td>
      <td>M</td>
      <td>M40</td>
      <td>11.212</td>
      <td>810281</td>
      <td>43.0</td>
    </tr>
    <tr>
      <th>2539950</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:42:06</td>
      <td>*Seattle, WA</td>
      <td>USA</td>
      <td>1985.0</td>
      <td>F</td>
      <td>W23</td>
      <td>10.635</td>
      <td>810282</td>
      <td>35.0</td>
    </tr>
    <tr>
      <th>2539951</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:49:20</td>
      <td>*Camano Island, WA</td>
      <td>USA</td>
      <td>1961.0</td>
      <td>M</td>
      <td>M55</td>
      <td>10.369</td>
      <td>11739</td>
      <td>59.0</td>
    </tr>
    <tr>
      <th>2539952</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:49:50</td>
      <td>*Clinton, WA</td>
      <td>USA</td>
      <td>1970.0</td>
      <td>M</td>
      <td>M45</td>
      <td>10.351</td>
      <td>80394</td>
      <td>50.0</td>
    </tr>
    <tr>
      <th>2539953</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:51:00</td>
      <td>*Seattle, WA</td>
      <td>USA</td>
      <td>1975.0</td>
      <td>F</td>
      <td>W40</td>
      <td>10.309</td>
      <td>140909</td>
      <td>45.0</td>
    </tr>
    <tr>
      <th>2539954</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>5:02:35</td>
      <td>*Sammamish, WA</td>
      <td>USA</td>
      <td>1979.0</td>
      <td>M</td>
      <td>M40</td>
      <td>9.915</td>
      <td>753889</td>
      <td>41.0</td>
    </tr>
  </tbody>
</table>
</div>




```python
# Drop columns: Athlete Club, Athlete Country, Athlete Year of Birth, Athlete Age Category
```


```python
df2 = df2.drop(['Athlete club','Athlete country','Athlete year of birth','Athlete age category'],axis=1)
```


```python
df2.head(10)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete gender</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
      <th>athlete_age</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2539945</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>3:17:55</td>
      <td>M</td>
      <td>15.158</td>
      <td>71287</td>
      <td>29.0</td>
    </tr>
    <tr>
      <th>2539946</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:02:32</td>
      <td>M</td>
      <td>12.369</td>
      <td>629508</td>
      <td>39.0</td>
    </tr>
    <tr>
      <th>2539947</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:07:57</td>
      <td>M</td>
      <td>12.099</td>
      <td>64838</td>
      <td>21.0</td>
    </tr>
    <tr>
      <th>2539948</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:22:02</td>
      <td>M</td>
      <td>11.449</td>
      <td>704450</td>
      <td>37.0</td>
    </tr>
    <tr>
      <th>2539949</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:27:34</td>
      <td>M</td>
      <td>11.212</td>
      <td>810281</td>
      <td>43.0</td>
    </tr>
    <tr>
      <th>2539950</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:42:06</td>
      <td>F</td>
      <td>10.635</td>
      <td>810282</td>
      <td>35.0</td>
    </tr>
    <tr>
      <th>2539951</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:49:20</td>
      <td>M</td>
      <td>10.369</td>
      <td>11739</td>
      <td>59.0</td>
    </tr>
    <tr>
      <th>2539952</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:49:50</td>
      <td>M</td>
      <td>10.351</td>
      <td>80394</td>
      <td>50.0</td>
    </tr>
    <tr>
      <th>2539953</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:51:00</td>
      <td>F</td>
      <td>10.309</td>
      <td>140909</td>
      <td>45.0</td>
    </tr>
    <tr>
      <th>2539954</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>5:02:35</td>
      <td>M</td>
      <td>9.915</td>
      <td>753889</td>
      <td>41.0</td>
    </tr>
  </tbody>
</table>
</div>




```python
# Clean up null values
```


```python
df2.isna().sum() # tells us where the nulls are
```




    Year of event                  0
    Event dates                    0
    Event name                     0
    Event distance/length          0
    Event number of finishers      0
    Athlete performance            0
    Athlete gender                 0
    Athlete average speed          0
    Athlete ID                     0
    athlete_age                  233
    dtype: int64




```python
df2[df2['athlete_age'].isna()==1] ## returns the records with null athlete_age
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete gender</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
      <th>athlete_age</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2547794</th>
      <td>2020</td>
      <td>25.01.2020</td>
      <td>North Carolina Fat Ass 50 Km</td>
      <td>50km</td>
      <td>57</td>
      <td>6:10:30</td>
      <td>M</td>
      <td>8.097</td>
      <td>811923</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>2551331</th>
      <td>2020</td>
      <td>19.01.2020</td>
      <td>Big Bend 50 - Fresno Creek 50K</td>
      <td>50km</td>
      <td>54</td>
      <td>4:46:34</td>
      <td>M</td>
      <td>10.469</td>
      <td>812656</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>2551336</th>
      <td>2020</td>
      <td>19.01.2020</td>
      <td>Big Bend 50 - Fresno Creek 50K</td>
      <td>50km</td>
      <td>54</td>
      <td>5:08:36</td>
      <td>M</td>
      <td>9.721</td>
      <td>812657</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>2551344</th>
      <td>2020</td>
      <td>19.01.2020</td>
      <td>Big Bend 50 - Fresno Creek 50K</td>
      <td>50km</td>
      <td>54</td>
      <td>5:54:04</td>
      <td>F</td>
      <td>8.473</td>
      <td>658221</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>2551348</th>
      <td>2020</td>
      <td>19.01.2020</td>
      <td>Big Bend 50 - Fresno Creek 50K</td>
      <td>50km</td>
      <td>54</td>
      <td>6:07:11</td>
      <td>M</td>
      <td>8.17</td>
      <td>812660</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>2746543</th>
      <td>2020</td>
      <td>17.10.2020</td>
      <td>Black River Trail Classic 50 Km</td>
      <td>50km</td>
      <td>8</td>
      <td>8:31:26</td>
      <td>F</td>
      <td>5.866</td>
      <td>857251</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>2749869</th>
      <td>2020</td>
      <td>17.10.2020</td>
      <td>MuleSkinner Endurance 50 Mile Race</td>
      <td>50mi</td>
      <td>27</td>
      <td>11:55:05</td>
      <td>M</td>
      <td>6.752</td>
      <td>857957</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>2755985</th>
      <td>2020</td>
      <td>10.10.2020</td>
      <td>Man Against Horse 50 Mile Race</td>
      <td>50mi</td>
      <td>23</td>
      <td>9:03:25</td>
      <td>M</td>
      <td>8.885</td>
      <td>859462</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>2755994</th>
      <td>2020</td>
      <td>10.10.2020</td>
      <td>Man Against Horse 50 Mile Race</td>
      <td>50mi</td>
      <td>23</td>
      <td>10:37:00</td>
      <td>M</td>
      <td>7.579</td>
      <td>398583</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>2755997</th>
      <td>2020</td>
      <td>10.10.2020</td>
      <td>Man Against Horse 50 Mile Race</td>
      <td>50mi</td>
      <td>23</td>
      <td>12:30:00</td>
      <td>M</td>
      <td>6.437</td>
      <td>859465</td>
      <td>NaN</td>
    </tr>
  </tbody>
</table>
<p>233 rows × 10 columns</p>
</div>




```python
# Remove the records with null athlete_age
```


```python
df2 = df2.dropna()
```


```python
df2.shape
```




    (25857, 10)




```python
# Check for duplicate values
```


```python
df2[df2.duplicated()== True] # Returns no duplicates
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete gender</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
      <th>athlete_age</th>
    </tr>
  </thead>
  <tbody>
  </tbody>
</table>
</div>




```python
# Reset index
```


```python
df2.reset_index(drop = True)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year of event</th>
      <th>Event dates</th>
      <th>Event name</th>
      <th>Event distance/length</th>
      <th>Event number of finishers</th>
      <th>Athlete performance</th>
      <th>Athlete gender</th>
      <th>Athlete average speed</th>
      <th>Athlete ID</th>
      <th>athlete_age</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>3:17:55</td>
      <td>M</td>
      <td>15.158</td>
      <td>71287</td>
      <td>29.0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:02:32</td>
      <td>M</td>
      <td>12.369</td>
      <td>629508</td>
      <td>39.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:07:57</td>
      <td>M</td>
      <td>12.099</td>
      <td>64838</td>
      <td>21.0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:22:02</td>
      <td>M</td>
      <td>11.449</td>
      <td>704450</td>
      <td>37.0</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:27:34</td>
      <td>M</td>
      <td>11.212</td>
      <td>810281</td>
      <td>43.0</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>25852</th>
      <td>2020</td>
      <td>03.10.2020</td>
      <td>Yankee Springs Fall Trail Run Festival</td>
      <td>50km</td>
      <td>30</td>
      <td>7:07:48</td>
      <td>F</td>
      <td>7.013</td>
      <td>816361</td>
      <td>62.0</td>
    </tr>
    <tr>
      <th>25853</th>
      <td>2020</td>
      <td>03.10.2020</td>
      <td>Yankee Springs Fall Trail Run Festival</td>
      <td>50km</td>
      <td>30</td>
      <td>7:27:22</td>
      <td>F</td>
      <td>6.706</td>
      <td>326469</td>
      <td>43.0</td>
    </tr>
    <tr>
      <th>25854</th>
      <td>2020</td>
      <td>03.10.2020</td>
      <td>Yankee Springs Fall Trail Run Festival</td>
      <td>50km</td>
      <td>30</td>
      <td>7:27:24</td>
      <td>F</td>
      <td>6.705</td>
      <td>372174</td>
      <td>58.0</td>
    </tr>
    <tr>
      <th>25855</th>
      <td>2020</td>
      <td>03.10.2020</td>
      <td>Yankee Springs Fall Trail Run Festival</td>
      <td>50km</td>
      <td>30</td>
      <td>7:38:30</td>
      <td>F</td>
      <td>6.543</td>
      <td>860349</td>
      <td>39.0</td>
    </tr>
    <tr>
      <th>25856</th>
      <td>2020</td>
      <td>03.10.2020</td>
      <td>Yankee Springs Fall Trail Run Festival</td>
      <td>50km</td>
      <td>30</td>
      <td>7:59:53</td>
      <td>M</td>
      <td>6.252</td>
      <td>770097</td>
      <td>40.0</td>
    </tr>
  </tbody>
</table>
<p>25857 rows × 10 columns</p>
</div>




```python
# Fix Data Types
```


```python
df2.dtypes
```




    Year of event                  int64
    Event dates                   object
    Event name                    object
    Event distance/length         object
    Event number of finishers      int64
    Athlete performance           object
    Athlete gender                object
    Athlete average speed         object
    Athlete ID                     int64
    athlete_age                  float64
    dtype: object




```python
df2['athlete_age'] = df2['athlete_age'].astype(int) ## Make athlete_age an integer
```


```python
df2.dtypes
```




    Year of event                 int64
    Event dates                  object
    Event name                   object
    Event distance/length        object
    Event number of finishers     int64
    Athlete performance          object
    Athlete gender               object
    Athlete average speed        object
    Athlete ID                    int64
    athlete_age                   int64
    dtype: object




```python
df2['Athlete average speed'] = df2['Athlete average speed'].astype(float)  ##Change athlete average speed to float data type
```


```python
df2.dtypes
```




    Year of event                  int64
    Event dates                   object
    Event name                    object
    Event distance/length         object
    Event number of finishers      int64
    Athlete performance           object
    Athlete gender                object
    Athlete average speed        float64
    Athlete ID                     int64
    athlete_age                    int64
    dtype: object




```python
# Rename Columns
```


```python
df2 = df2.rename(columns = {'Year of event':'year',
                            'Event dates':'race_day',
                            'Event name':'race_name',
                            'Event distance/length':'race_length',
                            'Event number of finishers':'race_number_of_finishers',
                            'Athlete performance':'athlete_performance',
                            'Athlete gender':'athlete_gender',
                            'Athlete average speed':'athlete_average_speed',
                            'Athlete ID':'athlete_id'
})
```


```python
df2.head(10)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>year</th>
      <th>race_day</th>
      <th>race_name</th>
      <th>race_length</th>
      <th>race_number_of_finishers</th>
      <th>athlete_performance</th>
      <th>athlete_gender</th>
      <th>athlete_average_speed</th>
      <th>athlete_id</th>
      <th>athlete_age</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2539945</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>3:17:55</td>
      <td>M</td>
      <td>15.158</td>
      <td>71287</td>
      <td>29</td>
    </tr>
    <tr>
      <th>2539946</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:02:32</td>
      <td>M</td>
      <td>12.369</td>
      <td>629508</td>
      <td>39</td>
    </tr>
    <tr>
      <th>2539947</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:07:57</td>
      <td>M</td>
      <td>12.099</td>
      <td>64838</td>
      <td>21</td>
    </tr>
    <tr>
      <th>2539948</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:22:02</td>
      <td>M</td>
      <td>11.449</td>
      <td>704450</td>
      <td>37</td>
    </tr>
    <tr>
      <th>2539949</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:27:34</td>
      <td>M</td>
      <td>11.212</td>
      <td>810281</td>
      <td>43</td>
    </tr>
    <tr>
      <th>2539950</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:42:06</td>
      <td>F</td>
      <td>10.635</td>
      <td>810282</td>
      <td>35</td>
    </tr>
    <tr>
      <th>2539951</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:49:20</td>
      <td>M</td>
      <td>10.369</td>
      <td>11739</td>
      <td>59</td>
    </tr>
    <tr>
      <th>2539952</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:49:50</td>
      <td>M</td>
      <td>10.351</td>
      <td>80394</td>
      <td>50</td>
    </tr>
    <tr>
      <th>2539953</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>4:51:00</td>
      <td>F</td>
      <td>10.309</td>
      <td>140909</td>
      <td>45</td>
    </tr>
    <tr>
      <th>2539954</th>
      <td>2020</td>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>5:02:35</td>
      <td>M</td>
      <td>9.915</td>
      <td>753889</td>
      <td>41</td>
    </tr>
  </tbody>
</table>
</div>




```python
# Rearrange the columns
```


```python
df3 = df2[['race_day','race_name','race_length','race_number_of_finishers','athlete_id','athlete_gender','athlete_age','athlete_performance','athlete_average_speed']]
```


```python
df3.head(10)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>race_day</th>
      <th>race_name</th>
      <th>race_length</th>
      <th>race_number_of_finishers</th>
      <th>athlete_id</th>
      <th>athlete_gender</th>
      <th>athlete_age</th>
      <th>athlete_performance</th>
      <th>athlete_average_speed</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2539945</th>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>71287</td>
      <td>M</td>
      <td>29</td>
      <td>3:17:55</td>
      <td>15.158</td>
    </tr>
    <tr>
      <th>2539946</th>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>629508</td>
      <td>M</td>
      <td>39</td>
      <td>4:02:32</td>
      <td>12.369</td>
    </tr>
    <tr>
      <th>2539947</th>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>64838</td>
      <td>M</td>
      <td>21</td>
      <td>4:07:57</td>
      <td>12.099</td>
    </tr>
    <tr>
      <th>2539948</th>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>704450</td>
      <td>M</td>
      <td>37</td>
      <td>4:22:02</td>
      <td>11.449</td>
    </tr>
    <tr>
      <th>2539949</th>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>810281</td>
      <td>M</td>
      <td>43</td>
      <td>4:27:34</td>
      <td>11.212</td>
    </tr>
    <tr>
      <th>2539950</th>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>810282</td>
      <td>F</td>
      <td>35</td>
      <td>4:42:06</td>
      <td>10.635</td>
    </tr>
    <tr>
      <th>2539951</th>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>11739</td>
      <td>M</td>
      <td>59</td>
      <td>4:49:20</td>
      <td>10.369</td>
    </tr>
    <tr>
      <th>2539952</th>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>80394</td>
      <td>M</td>
      <td>50</td>
      <td>4:49:50</td>
      <td>10.351</td>
    </tr>
    <tr>
      <th>2539953</th>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>140909</td>
      <td>F</td>
      <td>45</td>
      <td>4:51:00</td>
      <td>10.309</td>
    </tr>
    <tr>
      <th>2539954</th>
      <td>02.02.2020</td>
      <td>West Seattle Beach Run - Winter Edition</td>
      <td>50km</td>
      <td>20</td>
      <td>753889</td>
      <td>M</td>
      <td>41</td>
      <td>5:02:35</td>
      <td>9.915</td>
    </tr>
  </tbody>
</table>
</div>




```python
## Narrow down Sarasota & Everglades Runs
```


```python
df3[df3['race_name'] == 'Everglades 50 Mile Ultra Run ']
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>race_day</th>
      <th>race_name</th>
      <th>race_length</th>
      <th>race_number_of_finishers</th>
      <th>athlete_id</th>
      <th>athlete_gender</th>
      <th>athlete_age</th>
      <th>athlete_performance</th>
      <th>athlete_average_speed</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2591476</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>820757</td>
      <td>M</td>
      <td>27</td>
      <td>8:31:39</td>
      <td>9.436</td>
    </tr>
    <tr>
      <th>2591477</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>46432</td>
      <td>M</td>
      <td>39</td>
      <td>8:31:48</td>
      <td>9.433</td>
    </tr>
    <tr>
      <th>2591478</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>813617</td>
      <td>M</td>
      <td>34</td>
      <td>8:34:43</td>
      <td>9.380</td>
    </tr>
    <tr>
      <th>2591479</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>820758</td>
      <td>M</td>
      <td>33</td>
      <td>9:07:35</td>
      <td>8.817</td>
    </tr>
    <tr>
      <th>2591480</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>647115</td>
      <td>M</td>
      <td>30</td>
      <td>9:15:32</td>
      <td>8.691</td>
    </tr>
    <tr>
      <th>2591481</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>696063</td>
      <td>M</td>
      <td>26</td>
      <td>9:18:05</td>
      <td>8.651</td>
    </tr>
    <tr>
      <th>2591482</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>222509</td>
      <td>M</td>
      <td>23</td>
      <td>9:19:10</td>
      <td>8.634</td>
    </tr>
    <tr>
      <th>2591483</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>820759</td>
      <td>M</td>
      <td>36</td>
      <td>9:20:51</td>
      <td>8.608</td>
    </tr>
    <tr>
      <th>2591484</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>359359</td>
      <td>F</td>
      <td>26</td>
      <td>9:26:15</td>
      <td>8.526</td>
    </tr>
    <tr>
      <th>2591485</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>103020</td>
      <td>M</td>
      <td>42</td>
      <td>9:26:16</td>
      <td>8.526</td>
    </tr>
    <tr>
      <th>2591486</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>202097</td>
      <td>F</td>
      <td>46</td>
      <td>9:26:38</td>
      <td>8.521</td>
    </tr>
    <tr>
      <th>2591487</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>820760</td>
      <td>M</td>
      <td>28</td>
      <td>9:34:49</td>
      <td>8.399</td>
    </tr>
    <tr>
      <th>2591488</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>820761</td>
      <td>M</td>
      <td>38</td>
      <td>9:48:47</td>
      <td>8.200</td>
    </tr>
    <tr>
      <th>2591489</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>820762</td>
      <td>M</td>
      <td>40</td>
      <td>9:48:47</td>
      <td>8.200</td>
    </tr>
    <tr>
      <th>2591490</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>820763</td>
      <td>F</td>
      <td>35</td>
      <td>10:39:32</td>
      <td>7.549</td>
    </tr>
    <tr>
      <th>2591491</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>39534</td>
      <td>M</td>
      <td>47</td>
      <td>10:39:35</td>
      <td>7.549</td>
    </tr>
    <tr>
      <th>2591492</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>190251</td>
      <td>M</td>
      <td>44</td>
      <td>10:44:13</td>
      <td>7.494</td>
    </tr>
    <tr>
      <th>2591493</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>202096</td>
      <td>F</td>
      <td>58</td>
      <td>10:56:52</td>
      <td>7.350</td>
    </tr>
    <tr>
      <th>2591494</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>695761</td>
      <td>M</td>
      <td>33</td>
      <td>11:05:48</td>
      <td>7.251</td>
    </tr>
    <tr>
      <th>2591495</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>696060</td>
      <td>M</td>
      <td>30</td>
      <td>11:09:54</td>
      <td>7.207</td>
    </tr>
    <tr>
      <th>2591496</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>47609</td>
      <td>M</td>
      <td>40</td>
      <td>11:13:16</td>
      <td>7.171</td>
    </tr>
    <tr>
      <th>2591497</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>347938</td>
      <td>M</td>
      <td>49</td>
      <td>11:39:29</td>
      <td>6.902</td>
    </tr>
    <tr>
      <th>2591498</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>55213</td>
      <td>M</td>
      <td>51</td>
      <td>11:39:30</td>
      <td>6.902</td>
    </tr>
    <tr>
      <th>2591499</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>393456</td>
      <td>M</td>
      <td>57</td>
      <td>11:42:05</td>
      <td>6.877</td>
    </tr>
    <tr>
      <th>2591500</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>197745</td>
      <td>M</td>
      <td>43</td>
      <td>11:46:44</td>
      <td>6.831</td>
    </tr>
    <tr>
      <th>2591501</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>248521</td>
      <td>M</td>
      <td>46</td>
      <td>11:53:44</td>
      <td>6.764</td>
    </tr>
    <tr>
      <th>2591502</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>820764</td>
      <td>F</td>
      <td>45</td>
      <td>12:18:49</td>
      <td>6.535</td>
    </tr>
    <tr>
      <th>2591503</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>733944</td>
      <td>M</td>
      <td>27</td>
      <td>12:32:10</td>
      <td>6.419</td>
    </tr>
    <tr>
      <th>2591504</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>140763</td>
      <td>M</td>
      <td>68</td>
      <td>12:37:47</td>
      <td>6.371</td>
    </tr>
    <tr>
      <th>2591505</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>47616</td>
      <td>F</td>
      <td>52</td>
      <td>12:41:43</td>
      <td>6.338</td>
    </tr>
    <tr>
      <th>2591506</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>820765</td>
      <td>M</td>
      <td>41</td>
      <td>12:42:21</td>
      <td>6.333</td>
    </tr>
    <tr>
      <th>2591507</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>311648</td>
      <td>M</td>
      <td>54</td>
      <td>12:48:30</td>
      <td>6.282</td>
    </tr>
    <tr>
      <th>2591508</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>211177</td>
      <td>F</td>
      <td>38</td>
      <td>12:48:31</td>
      <td>6.282</td>
    </tr>
    <tr>
      <th>2591509</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>369928</td>
      <td>M</td>
      <td>58</td>
      <td>12:53:43</td>
      <td>6.240</td>
    </tr>
    <tr>
      <th>2591510</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>198005</td>
      <td>M</td>
      <td>55</td>
      <td>13:09:39</td>
      <td>6.114</td>
    </tr>
    <tr>
      <th>2591511</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>695776</td>
      <td>M</td>
      <td>51</td>
      <td>13:42:48</td>
      <td>5.868</td>
    </tr>
    <tr>
      <th>2591512</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>647125</td>
      <td>M</td>
      <td>56</td>
      <td>13:45:22</td>
      <td>5.850</td>
    </tr>
    <tr>
      <th>2591513</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>12531</td>
      <td>M</td>
      <td>42</td>
      <td>13:46:59</td>
      <td>5.838</td>
    </tr>
    <tr>
      <th>2591514</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>19081</td>
      <td>M</td>
      <td>52</td>
      <td>13:57:02</td>
      <td>5.768</td>
    </tr>
    <tr>
      <th>2591515</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>34961</td>
      <td>M</td>
      <td>49</td>
      <td>13:57:02</td>
      <td>5.768</td>
    </tr>
  </tbody>
</table>
</div>




```python
## Find specific runner ID
```


```python
df3[df3['athlete_id'] == 222509]
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>race_day</th>
      <th>race_name</th>
      <th>race_length</th>
      <th>race_number_of_finishers</th>
      <th>athlete_id</th>
      <th>athlete_gender</th>
      <th>athlete_age</th>
      <th>athlete_performance</th>
      <th>athlete_average_speed</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2591482</th>
      <td>14.03.2020</td>
      <td>Everglades 50 Mile Ultra Run</td>
      <td>50mi</td>
      <td>40</td>
      <td>222509</td>
      <td>M</td>
      <td>23</td>
      <td>9:19:10</td>
      <td>8.634</td>
    </tr>
    <tr>
      <th>2616900</th>
      <td>22.02.2020</td>
      <td>Manasota Track Club 50K</td>
      <td>50km</td>
      <td>36</td>
      <td>222509</td>
      <td>M</td>
      <td>23</td>
      <td>4:49:16</td>
      <td>10.371</td>
    </tr>
  </tbody>
</table>
</div>




```python
## Charts & Graphs
```


```python
sns.histplot(df3['race_length']) ## Count of Runners in 50km races vs 50mi races
```




    <Axes: xlabel='race_length', ylabel='Count'>




    
![png](output_70_1.png)
    



```python
sns.histplot(df3, x='race_length', hue = 'athlete_gender') ## Breakout count by gender
```




    <Axes: xlabel='race_length', ylabel='Count'>




    
![png](output_71_1.png)
    



```python
sns.displot(df3[df3['race_length'] == '50mi']['athlete_average_speed'])
```




    <seaborn.axisgrid.FacetGrid at 0x20025d550>




    
![png](output_72_1.png)
    



```python
sns.violinplot(data=df3,x='race_length',y='athlete_average_speed',hue='athlete_gender',split=True,inner='quart',linewidth=1)
```




    <Axes: xlabel='race_length', ylabel='athlete_average_speed'>




    
![png](output_73_1.png)
    



```python
sns.lmplot(data=df3,x='athlete_age',y='athlete_average_speed',hue='athlete_gender')
```




    <seaborn.axisgrid.FacetGrid at 0x211ff8a50>




    
![png](output_74_1.png)
    



```python
# Answers I want to find out from the data
```


```python
df3.dtypes
```




    race_day                     object
    race_name                    object
    race_length                  object
    race_number_of_finishers      int64
    athlete_id                    int64
    athlete_gender               object
    athlete_age                   int64
    athlete_performance          object
    athlete_average_speed       float64
    dtype: object




```python
# Difference in speed for the 50k, 50mi male to female
```


```python
df3.groupby(['race_length','athlete_gender'])['athlete_average_speed'].mean()
```




    race_length  athlete_gender
    50km         F                 7.083011
                 M                 7.738985
    50mi         F                 6.834371
                 M                 7.257633
    Name: athlete_average_speed, dtype: float64




```python
# What age groups are the best in the 50mi Race? (20+ race minimum)
```


```python
df2.query('race_length == "50mi"').groupby('athlete_age')['athlete_average_speed'].agg(['mean','count']).sort_values('mean',ascending=False).query('count>19')
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>mean</th>
      <th>count</th>
    </tr>
    <tr>
      <th>athlete_age</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>29</th>
      <td>7.902252</td>
      <td>135</td>
    </tr>
    <tr>
      <th>23</th>
      <td>7.779800</td>
      <td>55</td>
    </tr>
    <tr>
      <th>28</th>
      <td>7.575252</td>
      <td>107</td>
    </tr>
    <tr>
      <th>30</th>
      <td>7.569204</td>
      <td>157</td>
    </tr>
    <tr>
      <th>25</th>
      <td>7.540923</td>
      <td>91</td>
    </tr>
    <tr>
      <th>31</th>
      <td>7.451638</td>
      <td>138</td>
    </tr>
    <tr>
      <th>38</th>
      <td>7.430022</td>
      <td>231</td>
    </tr>
    <tr>
      <th>35</th>
      <td>7.422359</td>
      <td>195</td>
    </tr>
    <tr>
      <th>36</th>
      <td>7.403854</td>
      <td>185</td>
    </tr>
    <tr>
      <th>26</th>
      <td>7.379800</td>
      <td>75</td>
    </tr>
    <tr>
      <th>33</th>
      <td>7.379188</td>
      <td>149</td>
    </tr>
    <tr>
      <th>22</th>
      <td>7.367902</td>
      <td>41</td>
    </tr>
    <tr>
      <th>24</th>
      <td>7.354274</td>
      <td>73</td>
    </tr>
    <tr>
      <th>42</th>
      <td>7.327656</td>
      <td>209</td>
    </tr>
    <tr>
      <th>34</th>
      <td>7.319011</td>
      <td>182</td>
    </tr>
    <tr>
      <th>40</th>
      <td>7.310669</td>
      <td>236</td>
    </tr>
    <tr>
      <th>21</th>
      <td>7.304658</td>
      <td>38</td>
    </tr>
    <tr>
      <th>20</th>
      <td>7.293778</td>
      <td>27</td>
    </tr>
    <tr>
      <th>32</th>
      <td>7.287969</td>
      <td>162</td>
    </tr>
    <tr>
      <th>39</th>
      <td>7.283648</td>
      <td>227</td>
    </tr>
    <tr>
      <th>37</th>
      <td>7.220493</td>
      <td>221</td>
    </tr>
    <tr>
      <th>27</th>
      <td>7.201748</td>
      <td>119</td>
    </tr>
    <tr>
      <th>41</th>
      <td>7.197017</td>
      <td>179</td>
    </tr>
    <tr>
      <th>45</th>
      <td>7.130667</td>
      <td>156</td>
    </tr>
    <tr>
      <th>47</th>
      <td>7.085410</td>
      <td>156</td>
    </tr>
    <tr>
      <th>44</th>
      <td>7.052642</td>
      <td>179</td>
    </tr>
    <tr>
      <th>51</th>
      <td>7.019379</td>
      <td>124</td>
    </tr>
    <tr>
      <th>46</th>
      <td>6.897236</td>
      <td>174</td>
    </tr>
    <tr>
      <th>43</th>
      <td>6.884225</td>
      <td>187</td>
    </tr>
    <tr>
      <th>52</th>
      <td>6.847400</td>
      <td>130</td>
    </tr>
    <tr>
      <th>55</th>
      <td>6.828623</td>
      <td>69</td>
    </tr>
    <tr>
      <th>54</th>
      <td>6.805506</td>
      <td>83</td>
    </tr>
    <tr>
      <th>49</th>
      <td>6.789553</td>
      <td>159</td>
    </tr>
    <tr>
      <th>57</th>
      <td>6.783205</td>
      <td>78</td>
    </tr>
    <tr>
      <th>53</th>
      <td>6.736969</td>
      <td>96</td>
    </tr>
    <tr>
      <th>56</th>
      <td>6.708373</td>
      <td>67</td>
    </tr>
    <tr>
      <th>48</th>
      <td>6.696853</td>
      <td>136</td>
    </tr>
    <tr>
      <th>59</th>
      <td>6.672072</td>
      <td>83</td>
    </tr>
    <tr>
      <th>50</th>
      <td>6.671541</td>
      <td>172</td>
    </tr>
    <tr>
      <th>64</th>
      <td>6.620727</td>
      <td>22</td>
    </tr>
    <tr>
      <th>58</th>
      <td>6.582328</td>
      <td>67</td>
    </tr>
    <tr>
      <th>63</th>
      <td>6.514806</td>
      <td>31</td>
    </tr>
    <tr>
      <th>61</th>
      <td>6.358355</td>
      <td>31</td>
    </tr>
    <tr>
      <th>62</th>
      <td>6.272730</td>
      <td>37</td>
    </tr>
    <tr>
      <th>60</th>
      <td>6.261788</td>
      <td>33</td>
    </tr>
  </tbody>
</table>
</div>




```python
## Which age groups have the worst speed?
```


```python
df2.query('race_length == "50mi"').groupby('athlete_age')['athlete_average_speed'].agg(['mean','count']).sort_values('mean',ascending=True).query('count>9')
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>mean</th>
      <th>count</th>
    </tr>
    <tr>
      <th>athlete_age</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>70</th>
      <td>5.470667</td>
      <td>12</td>
    </tr>
    <tr>
      <th>65</th>
      <td>5.934786</td>
      <td>14</td>
    </tr>
    <tr>
      <th>68</th>
      <td>5.957500</td>
      <td>10</td>
    </tr>
    <tr>
      <th>67</th>
      <td>6.114909</td>
      <td>11</td>
    </tr>
    <tr>
      <th>66</th>
      <td>6.194300</td>
      <td>10</td>
    </tr>
    <tr>
      <th>60</th>
      <td>6.261788</td>
      <td>33</td>
    </tr>
    <tr>
      <th>62</th>
      <td>6.272730</td>
      <td>37</td>
    </tr>
    <tr>
      <th>61</th>
      <td>6.358355</td>
      <td>31</td>
    </tr>
    <tr>
      <th>63</th>
      <td>6.514806</td>
      <td>31</td>
    </tr>
    <tr>
      <th>58</th>
      <td>6.582328</td>
      <td>67</td>
    </tr>
    <tr>
      <th>64</th>
      <td>6.620727</td>
      <td>22</td>
    </tr>
    <tr>
      <th>50</th>
      <td>6.671541</td>
      <td>172</td>
    </tr>
    <tr>
      <th>59</th>
      <td>6.672072</td>
      <td>83</td>
    </tr>
    <tr>
      <th>48</th>
      <td>6.696853</td>
      <td>136</td>
    </tr>
    <tr>
      <th>56</th>
      <td>6.708373</td>
      <td>67</td>
    </tr>
    <tr>
      <th>53</th>
      <td>6.736969</td>
      <td>96</td>
    </tr>
    <tr>
      <th>57</th>
      <td>6.783205</td>
      <td>78</td>
    </tr>
    <tr>
      <th>49</th>
      <td>6.789553</td>
      <td>159</td>
    </tr>
    <tr>
      <th>54</th>
      <td>6.805506</td>
      <td>83</td>
    </tr>
    <tr>
      <th>55</th>
      <td>6.828623</td>
      <td>69</td>
    </tr>
    <tr>
      <th>52</th>
      <td>6.847400</td>
      <td>130</td>
    </tr>
    <tr>
      <th>43</th>
      <td>6.884225</td>
      <td>187</td>
    </tr>
    <tr>
      <th>46</th>
      <td>6.897236</td>
      <td>174</td>
    </tr>
    <tr>
      <th>51</th>
      <td>7.019379</td>
      <td>124</td>
    </tr>
    <tr>
      <th>44</th>
      <td>7.052642</td>
      <td>179</td>
    </tr>
    <tr>
      <th>47</th>
      <td>7.085410</td>
      <td>156</td>
    </tr>
    <tr>
      <th>45</th>
      <td>7.130667</td>
      <td>156</td>
    </tr>
    <tr>
      <th>41</th>
      <td>7.197017</td>
      <td>179</td>
    </tr>
    <tr>
      <th>27</th>
      <td>7.201748</td>
      <td>119</td>
    </tr>
    <tr>
      <th>37</th>
      <td>7.220493</td>
      <td>221</td>
    </tr>
    <tr>
      <th>39</th>
      <td>7.283648</td>
      <td>227</td>
    </tr>
    <tr>
      <th>32</th>
      <td>7.287969</td>
      <td>162</td>
    </tr>
    <tr>
      <th>20</th>
      <td>7.293778</td>
      <td>27</td>
    </tr>
    <tr>
      <th>21</th>
      <td>7.304658</td>
      <td>38</td>
    </tr>
    <tr>
      <th>40</th>
      <td>7.310669</td>
      <td>236</td>
    </tr>
    <tr>
      <th>34</th>
      <td>7.319011</td>
      <td>182</td>
    </tr>
    <tr>
      <th>42</th>
      <td>7.327656</td>
      <td>209</td>
    </tr>
    <tr>
      <th>24</th>
      <td>7.354274</td>
      <td>73</td>
    </tr>
    <tr>
      <th>22</th>
      <td>7.367902</td>
      <td>41</td>
    </tr>
    <tr>
      <th>33</th>
      <td>7.379188</td>
      <td>149</td>
    </tr>
    <tr>
      <th>26</th>
      <td>7.379800</td>
      <td>75</td>
    </tr>
    <tr>
      <th>36</th>
      <td>7.403854</td>
      <td>185</td>
    </tr>
    <tr>
      <th>35</th>
      <td>7.422359</td>
      <td>195</td>
    </tr>
    <tr>
      <th>38</th>
      <td>7.430022</td>
      <td>231</td>
    </tr>
    <tr>
      <th>31</th>
      <td>7.451638</td>
      <td>138</td>
    </tr>
    <tr>
      <th>19</th>
      <td>7.506133</td>
      <td>15</td>
    </tr>
    <tr>
      <th>25</th>
      <td>7.540923</td>
      <td>91</td>
    </tr>
    <tr>
      <th>30</th>
      <td>7.569204</td>
      <td>157</td>
    </tr>
    <tr>
      <th>28</th>
      <td>7.575252</td>
      <td>107</td>
    </tr>
    <tr>
      <th>23</th>
      <td>7.779800</td>
      <td>55</td>
    </tr>
    <tr>
      <th>29</th>
      <td>7.902252</td>
      <td>135</td>
    </tr>
  </tbody>
</table>
</div>




```python

```


```python

```


```python

```


```python

```


```python

```


```python

```


```python

```


```python

```
