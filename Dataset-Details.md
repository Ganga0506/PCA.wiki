<html><head></head><body><p>Yes — what I sent <strong>was</strong> Markdown, but GitHub Wiki Markdown can look confusing because emojis and tables sometimes make it feel “not Markdown.”</p>
<p>Here is the <strong>clean, plain Markdown version</strong> with <strong>no emojis</strong>, no styling tricks — just pure GitHub-compatible Markdown.</p>
<hr>
<h1>Dataset Details</h1>
<p>This project uses the classic Auto MPG dataset containing various vehicle specifications from 1970–1982. This page explains the dataset structure, cleaning steps, and the final version used for PCA.</p>
<hr>
<h2>Dataset Summary</h2>
<ul>
<li>
<p><strong>Original Columns:</strong><br>
mpg, cylinders, displacement, horsepower, weight, acceleration, year, origin, name</p>
</li>
<li>
<p><strong>Problematic Values:</strong><br>
Rows with <code inline="">horsepower = '?'</code> were removed.</p>
</li>
<li>
<p><strong>Column Dropped:</strong><br>
<code inline="">name</code> (categorical with many unique values)</p>
</li>
<li>
<p><strong>Final Shape After Cleaning:</strong><br>
<strong>392 rows × 8 numerical features</strong></p>
</li>
</ul>
<hr>
<h2>Original Columns (Detailed)</h2>

Column | Type | Description
-- | -- | --
mpg | Continuous | Miles per gallon (fuel efficiency)
cylinders | Integer | Number of engine cylinders
displacement | Continuous | Engine size (cubic inches)
horsepower | Continuous (after cleaning) | Engine horsepower; contains '?' in raw data
weight | Continuous | Vehicle weight (lbs)
acceleration | Continuous | 0–60 mph acceleration time
year | Integer | Model year (1970–1982)
origin | Categorical (1–3) | 1 = USA, 2 = Europe, 3 = Asia
name | String | Car model name (dropped for PCA)


<hr>
<h2>Why the "name" Column Was Removed</h2>
<ul>
<li>
<p>It is a text field with many unique values.</p>
</li>
<li>
<p>PCA only works on numeric features.</p>
</li>
<li>
<p>One-hot encoding would create many sparse columns.</p>
</li>
<li>
<p>The name of the car does not meaningfully contribute to understanding variance.</p>
</li>
</ul>
<hr>
<h2>Description of Each Feature Used in PCA</h2>
<h3>mpg</h3>
<p>Miles per gallon; measures fuel efficiency.</p>
<h3>cylinders</h3>
<p>Number of engine cylinders; rough indicator of engine size.</p>
<h3>displacement</h3>
<p>Engine size in cubic inches; strongly related to horsepower and weight.</p>
<h3>horsepower</h3>
<p>Engine horsepower; required cleaning to remove '?'.</p>
<h3>weight</h3>
<p>Vehicle weight in pounds.</p>
<h3>acceleration</h3>
<p>Time in seconds to reach 60 mph.</p>
<h3>year</h3>
<p>Model year (1970–1982).</p>
<h3>origin</h3>
<p>Categorical variable indicating region of manufacture (1–3).</p>
<hr>
<h2>Summary Statistics (Optional)</h2>
<p>You can fill this in with the numbers from your notebook.</p>
<p>Example structure:</p>
<pre><code>mpg:
  mean: XX.X
  min: XX
  max: XX

horsepower:
  mean: XX.X
  min: XX
  max: XX

weight:
  mean: XXXX
  min: XXXX
  max: XXXX

origin:
  categories: 1, 2, 3
</code></pre>
<hr>
<p>If you want, I can generate the <strong>Cleaning &amp; Preprocessing</strong> page next — also in clean Markdown format.</p></body></html>