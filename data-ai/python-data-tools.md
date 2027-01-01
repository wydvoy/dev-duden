# Python data tools

NumPy, pandas, notebooks and other tools for working with data in Python.

### NumPy (ndarray)
**Meaning:** The core Python library for numerical arrays. Its ndarray stores values of one type in a block of memory with a shape, and operations run over whole arrays in compiled code. Many data and machine learning libraries build on or mirror it.
**Usage:** "Print the ndarray's shape and dtype before you blame the model."
**Related:** tensor, vectorization, broadcasting, DataFrame
**Plain:** A Python tool for doing math on large grids of numbers quickly.
**Simple:** Instead of adding tax to a thousand prices one by one, you tell the whole column at once.

### DataFrame
**Meaning:** A two-dimensional table with named columns that can each have their own type, the main structure in pandas and Polars. You filter, join, group and reshape it to explore and prepare data.
**Usage:** "Load the CSV into a DataFrame and check for missing values."
**Related:** Series (pandas Series), index (pandas index), pandas, Polars
**Plain:** A table inside a program, with rows and named columns, like a spreadsheet you control with code.
**Simple:** A class list with columns for name, age and score, which you can sort or filter with one line.

### Series (pandas Series)
**Meaning:** A one-dimensional labeled array in pandas, typically one column of a DataFrame. Operations between Series match values by index label, not just by position.
**Usage:** "Selecting with single brackets gives you a Series, double brackets give a DataFrame."
**Related:** DataFrame, index (pandas index), NumPy (ndarray), dtype
**Plain:** One column of a table, where every value has a row label.
**Simple:** A list of temperatures where each one is tagged with its date.

### index (pandas index)
**Meaning:** The row labels of a pandas Series or DataFrame. It is used for lookup and joins, and arithmetic between objects aligns on it. Labels need not be unique.
**Usage:** "The sum is all NaN because the two frames have different indexes, reset them first."
**Related:** DataFrame, loc and iloc, MultiIndex (hierarchical index), reset_index
**Plain:** The names attached to each row of a table, which the program uses to find and match rows.
**Simple:** Two lists of scores are added by matching student names, not by which line each score is on.

### MultiIndex (hierarchical index)
**Meaning:** A pandas index with several levels, such as country and then year, for rows or columns. It often results from grouping by several keys or pivoting, and lets you select by outer or combined labels.
**Usage:** "The groupby left a MultiIndex, call reset_index if you want flat columns."
**Related:** index (pandas index), groupby, pivot table, DataFrame
**Plain:** Row or column labels with layers, like a main heading with subheadings.
**Simple:** A filing cabinet sorted by country first and then by year inside each country's drawer.

### loc and iloc
**Meaning:** Two pandas accessors for selecting data. loc uses labels and boolean masks, and its label slices include the end. iloc uses integer positions, and its slices exclude the end like normal Python.
**Usage:** "Use iloc for the first five rows, loc if you mean the row labeled 5."
**Related:** index (pandas index), boolean mask (filtering rows), DataFrame
**Plain:** One way picks rows by their name, the other by their place in line.
**Simple:** Asking for "the student called Ana" versus "the third student from the front".

### boolean mask (filtering rows)
**Meaning:** A series or array of true and false values, usually produced by a comparison, used to select the matching rows. In pandas, combine conditions with & or | and put each condition in parentheses.
**Usage:** "Build a mask for active users in Germany and pass it to loc."
**Related:** loc and iloc, DataFrame, NumPy (ndarray), vectorization
**Plain:** A list of yes and no, one per row, that decides which rows to keep.
**Simple:** Going down a guest list, ticking who is over 18, then letting in only the ticked names.

### SettingWithCopyWarning (chained assignment)
**Meaning:** A warning in pandas before 3.0 that an assignment such as selecting twice and then setting might change a temporary copy instead of the original. Since pandas 3.0, Copy-on-Write means chained assignment never updates the original, so assign in one loc step.
**Usage:** "Replace the chained bracket assignment with a single loc call and the problem goes away."
**Related:** loc and iloc, DataFrame, boolean mask (filtering rows), Copy-on-Write
**Plain:** A message from a Python data tool saying your change may not reach the real table. Newer versions simply never apply such changes to it.
**Simple:** You photocopy a page and correct the copy, expecting the original book to change.

### copy-on-write (pandas)
**Meaning:** The pandas rule that any DataFrame or Series derived from another behaves as an independent copy. Data may be shared behind the scenes, but it is copied as soon as one side is modified. It became the default in pandas 3.0 and ends chained assignment.
**Usage:** "With copy-on-write, that filtered frame won't update the original, so assign through loc on the source instead."
**Related:** chained assignment, SettingWithCopyWarning, loc, DataFrame
**Plain:** When you take part of a table and change it, the original table stays as it was. The computer only makes a real copy when it has to.
**Simple:** A shared document where your first edit quietly gives you your own version, so the others still see the old one.

### groupby (split-apply-combine)
**Meaning:** Splitting a table's rows into groups by one or more key columns, computing something for each group, and putting the results back together. In pandas it returns one value per group with agg, or a value for every original row with transform.
**Usage:** "Do a groupby on customer ID and take the sum of order value, then join it back as a feature."
**Related:** aggregation, pivot table, transform, window function
**Plain:** Grouping sorts rows into piles that share something, such as the same city, and then works out a total or average for each pile.
**Simple:** Sorting receipts into one stack per month and adding up each stack to see what every month cost.

### merge and join (pandas merge)
**Meaning:** Combining two DataFrames by matching values in key columns or indexes, keeping matches only or also unmatched rows depending on the join type. Keys repeated on both sides multiply rows, which the validate argument can catch.
**Usage:** "The row count doubled after the merge, so the lookup table must have duplicate product IDs."
**Related:** inner join, left join, primary key, concat
**Plain:** Merging puts two tables side by side by matching rows that share a value, such as the same customer number.
**Simple:** Matching a list of names and phone numbers with a list of names and addresses. A name listed twice shows up twice in the result.

### concat (pandas concat)
**Meaning:** The pandas function that glues DataFrames or Series together along an axis, either stacking rows or placing columns next to each other. It lines them up by labels, so mismatched column names or indexes produce missing values.
**Usage:** "Collect the monthly frames in a list and concat them once, not inside the loop."
**Related:** merge and join, axis, index alignment, DataFrame
**Plain:** Concat sticks tables together, one under the other or next to each other, without searching for matching records the way a merge does.
**Simple:** Stapling January's sales sheet under December's. If one sheet has an extra column, the other's rows are blank there.

### pivot table
**Meaning:** A summary that turns the values of one column into row labels and another into column headers, with an aggregated number in each cell. In pandas, pivot_table aggregates repeated combinations, while pivot only reshapes and fails on duplicates.
**Usage:** "Make a pivot table of revenue by region and month so we can spot the weak quarter."
**Related:** groupby, melt, crosstab, aggregation
**Plain:** A pivot table turns a long list of records into a compact grid that shows totals or averages for each combination of two things.
**Simple:** From a long list of every sale, you get a grid with shops down the side, months across the top and totals in the boxes.

### melt (wide to long, tidy data)
**Meaning:** Reshaping a wide table so that several columns become rows, with one column naming the original column and one holding its value. The result is the tidy, long layout that many plotting and modeling tools expect.
**Usage:** "Melt the year columns into year and value, then Seaborn can color the lines by country."
**Related:** pivot table, reshaping, tidy data, DataFrame
**Plain:** Melting turns a wide table with many similar columns into a tall one, where every line holds just one measurement.
**Simple:** A grade sheet with one column per subject becomes a list with lines like student, subject, grade.

### vectorized operation
**Meaning:** An operation written on a whole array or column at once, such as adding two columns, with the loop running in optimized compiled code instead of Python. In pandas it is usually far faster than a row-wise apply, which calls a Python function for every row.
**Usage:** "Replace that row-wise apply with one vectorized operation on the whole column."
**Related:** NumPy, broadcasting, array, SIMD
**Plain:** You tell the computer to do the same thing to a whole list of numbers in one command, and it does that very quickly.
**Simple:** Saying everyone add five to your number, instead of walking to each person and asking them in turn.

### dtype (data type)
**Meaning:** The type that says how every element of a NumPy array or pandas column is stored, such as int64, float32 or datetime. It decides memory use, precision and which operations work, and a wrong one can silently spoil results.
**Usage:** "Check the dtypes after loading, the zip code came in as an integer and lost its leading zero."
**Related:** object dtype, category dtype, float32, type casting
**Plain:** The data type tells the computer whether a column holds whole numbers, decimals, dates or text, and how much space each entry gets.
**Simple:** A form box meant only for numbers turns the postcode 01067 into 1067.

### object dtype
**Meaning:** The catch-all pandas and NumPy type where each element is a reference to an arbitrary Python object. It often signals mixed values or numbers stored as text, and it is slow and memory hungry. Older pandas versions also used it for ordinary strings.
**Usage:** "The price column is object dtype because a few rows contain the word unknown."
**Related:** dtype, category dtype, to_numeric, data cleaning
**Plain:** This type means a column can hold anything at all. It often shows that something messy slipped into the data, such as text among numbers.
**Simple:** A drawer labeled miscellaneous. Anything fits inside, but you have to pick up each item to learn what it is.

### category dtype
**Meaning:** A pandas type that stores each distinct value once and replaces the column entries with small integer codes. It saves much memory for repeated values such as country names, and it can define a meaningful order like low, medium, high.
**Usage:** "Convert the status column to category and the frame fits in memory again."
**Related:** dtype, label encoding, memory footprint, object dtype
**Plain:** When the same few words repeat thousands of times, the computer stores each word once and then only a short number per row.
**Simple:** A survey sheet where you write 1, 2 or 3 and keep one small key saying what each number means.

### datetime parsing (to_datetime)
**Meaning:** Converting text or numbers into real timestamp values, usually with pandas to_datetime. Giving the exact format avoids mixing up day and month, and time zones need to be set deliberately so events from different sources line up.
**Usage:** "Pass the format to to_datetime, otherwise 03/04 might be read as March when it means April."
**Related:** time zone, UTC, resampling, dtype
**Plain:** Dates often arrive as plain text. Parsing turns them into real dates that a program can sort, compare and count with.
**Simple:** 01/02 means January 2 to one person and February 1 to another. You have to say which rule applies.

### resampling (time series resample)
**Meaning:** Regrouping time-stamped data to a different frequency, such as turning per-minute readings into daily totals or filling daily data out to hourly steps. Going coarser needs an aggregation, going finer needs a rule for the gaps.
**Usage:** "Resample the events to daily counts before plotting, the raw timestamps are just noise."
**Related:** datetime parsing, rolling window, interpolation, groupby
**Plain:** Resampling changes how finely time is sliced, for example from every minute to every day.
**Simple:** Adding up a shop's receipts into one total per day, so you look at 30 numbers instead of thousands.

### NaN (not a number, missing value)
**Meaning:** A special floating-point value that NumPy and pandas commonly use to mark missing numeric data. It is not equal to itself, so you test for it with isna, and many pandas summaries skip it by default while plain NumPy ones return NaN.
**Usage:** "Comparing with NaN found nothing, use isna to pick out the missing rows."
**Related:** dropna and fillna, null, imputation, dtype
**Plain:** NaN stands for not a number. In data tables it usually means the value for that spot is missing.
**Simple:** A blank box on a form. It is not zero, and two blank boxes don't tell you that both people gave the same answer.

### dropna and fillna
**Meaning:** The two basic pandas methods for missing values: dropna removes rows or columns that contain them, fillna replaces them with a chosen value. Either choice can bias results, so it helps to check first why the values are missing.
**Usage:** "Don't just dropna on the whole frame, you'd lose half the rows over one optional column."
**Related:** NaN, imputation, data cleaning, isna
**Plain:** When a table has gaps, you can throw those lines out or write something sensible into the empty spots.
**Simple:** For a survey with unanswered questions, you either set the sheet aside or note a default such as unknown.

### duplicated rows (drop_duplicates)
**Meaning:** Records that appear more than once, found in pandas with duplicated and removed with drop_duplicates, across all columns or only chosen key columns. Leftover copies inflate counts and can leak the same example into training and test data.
**Usage:** "Drop duplicates on order ID and keep the latest, the export job ran twice."
**Related:** deduplication, data leakage, primary key, value_counts
**Plain:** The same entry sometimes lands in a table twice. Finding and removing the extras keeps totals honest.
**Simple:** A guest list with one person written down twice makes you order one meal too many.

### value_counts
**Meaning:** A pandas method that counts how often each distinct value occurs in a column, sorted from most to least frequent. With normalize it shows shares instead, and dropna=False includes missing values. It is a fast first check for typos and class imbalance.
**Usage:** "Run value_counts on the label column first, I suspect almost everything is negative."
**Related:** groupby, class imbalance, describe, histogram
**Plain:** It answers how many times each different answer appears in a column of a table.
**Simple:** Tallying votes: tea 14, coffee 31, cofee 1. The tally also exposes the misspelling.

### describe (summary statistics)
**Meaning:** A pandas method that prints a quick statistical overview: for numeric columns the count, mean, standard deviation, minimum, quartiles and maximum, and for text columns counts and the most frequent value. It helps spot impossible values and gaps early.
**Usage:** "Describe shows a minimum age of minus one, so someone used that as a missing marker."
**Related:** mean, quartile and IQR, value_counts, exploratory data analysis
**Plain:** One command gives a short report about each column: how many entries, the average, the smallest and the largest.
**Simple:** A class report showing average, best and worst score. A best score of 400 out of 100 tells you something is wrong.

### head and tail (preview rows)
**Meaning:** Methods that return the first or last few rows of a DataFrame, five by default. Developers use them to check that columns, types and parsing look right without printing millions of rows. The first rows alone may not be representative.
**Usage:** "Print head and tail after loading, the file often ends with a summary line we need to cut."
**Related:** DataFrame, sample, describe, read_csv
**Plain:** These commands show just the top or bottom lines of a big table, so you can take a quick look.
**Simple:** Reading the first and last page of a thick binder to check it is the right one.

### read_csv
**Meaning:** The pandas function that loads a delimited text file into a DataFrame. Its arguments control separator, encoding, column types, date parsing and which values count as missing, and relying on guessed defaults is a common source of silent errors.
**Usage:** "Set the dtype for the ID column in read_csv, or it turns into a float."
**Related:** DataFrame, CSV delimiter problem, UnicodeDecodeError in CSV, chunked reading
**Plain:** It reads a CSV file, a simple text table with values separated by commas or similar marks, into a table your program can work with.
**Simple:** Like a spreadsheet's import dialog: pick the wrong separator and everything lands in one column.

### chunked reading (chunksize)
**Meaning:** Loading a large file piece by piece, for example with the chunksize argument of read_csv, which yields one smaller DataFrame at a time. Each piece is filtered or aggregated and then released, so the whole file never has to fit in memory.
**Usage:** "Read it in chunks of a hundred thousand rows and keep only the running totals."
**Related:** read_csv, memory footprint, streaming, Dask
**Plain:** Instead of opening a huge file all at once, the program reads a bit, handles it, and then reads the next bit.
**Simple:** Washing a mountain of laundry in several loads because it will never fit into the machine at once.

### UnicodeDecodeError in CSV (wrong file encoding)
**Meaning:** The Python error raised when a file's bytes don't fit the encoding used to read it, often a Windows or Latin-1 export opened as UTF-8. The fix is to find the real encoding and pass it, not to silently drop characters.
**Usage:** "The customer export fails on the umlauts, try encoding cp1252 in read_csv."
**Related:** character encoding, UTF-8, read_csv, cp1252
**Plain:** Computers store letters as numbers, and there are several numbering systems. The error means the file was written with a different one than the program expects.
**Simple:** Reading a secret code with the wrong key sheet: most letters work until one symbol makes no sense.

### CSV delimiter problem (semicolon, quoting)
**Meaning:** An import failure where the separator or quoting doesn't match the file, so everything lands in one column or values shift sideways. Typical causes are semicolon-separated exports from locales with decimal commas, and unescaped quotes or line breaks inside text.
**Usage:** "That file uses semicolons and decimal commas, set sep and decimal before loading."
**Related:** read_csv, delimiter, quoting, data cleaning
**Plain:** A CSV file marks where one value ends and the next begins. If the program looks for the wrong mark, the columns get jumbled.
**Simple:** In an address written with commas, a company called Smith, Sons gets split into two columns unless the name is put in quotes.

### method chaining (pandas pipe)
**Meaning:** Writing a series of DataFrame transformations as one sequence of method calls, each working on the previous result, with pipe to include your own functions. It avoids throwaway variables and shows the preparation steps in order.
**Usage:** "Chain the filter, rename and groupby, and put our cleaning function in with pipe."
**Related:** DataFrame, assign, groupby, data pipeline
**Plain:** Steps are written one after another, each one taking over where the last one stopped, so the whole recipe reads from top to bottom.
**Simple:** An assembly line: wash, then cut, then pack, with no need to put the item away between stations.

### lazy evaluation (lazy frame)
**Meaning:** A DataFrame style, found in tools such as Polars and Spark, where operations only build a query plan and nothing runs until a result is requested. The engine can then skip unneeded columns, filter early and process data in pieces.
**Usage:** "Scan the Parquet files lazily and collect at the end, so only the needed columns get read."
**Related:** query plan, Polars, collect, predicate pushdown
**Plain:** The computer first writes down everything you ask for and only does the work when you want to see the answer, so it can plan a shortcut.
**Simple:** You finish the whole shopping list before leaving, then walk one efficient route through the store.

### collect (Spark action)
**Meaning:** A Spark action that runs the planned computation and brings every resulting row from the cluster to the driver program. On large data this can exhaust the driver's memory, so people filter, aggregate or take a few rows first.
**Usage:** "Don't call collect on the full table, write it out to storage or use take to peek."
**Related:** lazy evaluation, driver, transformation, Apache Spark
**Plain:** The data is spread over many computers. Collect does the pending work and sends all results to one of them.
**Simple:** Asking every branch office to mail all their files to headquarters. Fine for a few pages, a disaster for whole archives.

### Dask
**Meaning:** A Python library that splits arrays, DataFrames and custom tasks into pieces and schedules them in parallel on one machine or a cluster. Its interfaces resemble NumPy and pandas but don't cover everything, and results are computed on demand.
**Usage:** "The data no longer fits in memory, so we switched the aggregation to a Dask DataFrame."
**Related:** lazy evaluation, Ray, Apache Spark, chunked reading
**Plain:** Dask lets Python handle data too big or slow for one go by dividing the work into many small jobs that run side by side.
**Simple:** Counting a huge jar of coins by giving a handful to each friend and adding up their totals.

### Ray
**Meaning:** An open source framework for running Python functions and stateful objects across many cores or machines. It is used for distributed data processing, model training, hyperparameter tuning and model serving.
**Usage:** "We run the tuning trials on Ray so each one gets its own GPU."
**Related:** distributed training, Dask, hyperparameter tuning, model serving
**Plain:** Ray helps a Python program spread its work over a group of computers without writing all the coordination yourself.
**Simple:** A dispatcher handing delivery jobs to whichever driver is free.

### Modin
**Meaning:** A library that mimics the pandas interface and runs operations in parallel on all cores or a cluster, using an engine such as Ray or Dask. Often only the import line changes, though unsupported operations fall back to pandas.
**Usage:** "Try swapping the import to Modin and see whether the loading step gets faster."
**Related:** DataFrame, Dask, Ray, parallelism
**Plain:** Modin aims to speed up existing table code by letting all parts of the processor work on it, with very few changes.
**Simple:** The same to-do list, now shared among eight helpers instead of one person doing it all.

### RAPIDS cuDF
**Meaning:** A DataFrame library from NVIDIA's RAPIDS suite that runs pandas-like operations on the GPU. It can be used directly or as an accelerator for existing pandas code, falling back to the CPU for unsupported parts.
**Usage:** "The join takes forever on CPU, let's try cuDF on the GPU box."
**Related:** GPU, CUDA, DataFrame, Polars
**Plain:** cuDF does table work on a graphics processor, a chip that handles a very large number of similar calculations at once.
**Simple:** Instead of a few fast clerks, thousands of simple helpers each handle a few rows at the same time.

### Ibis
**Meaning:** A Python DataFrame library that translates your expressions into the query language of a chosen backend, such as DuckDB or a cloud warehouse. The same code can run locally during development and on large data later, with lazy execution.
**Usage:** "We prototype against DuckDB with Ibis and point the same code at the warehouse in production."
**Related:** DuckDB, lazy evaluation, data warehouse, SQL
**Plain:** You write your data steps once in Python, and Ibis turns them into instructions that different database systems understand.
**Simple:** A travel plug adapter: the same device works with sockets in different countries.

### PyArrow
**Meaning:** The Python library for Apache Arrow, a columnar in-memory format. It reads and writes Parquet and other files, and lets tools such as pandas, Polars and DuckDB exchange data with little or no copying.
**Usage:** "Install PyArrow, pandas needs it to write our Parquet files."
**Related:** Apache Arrow, Parquet, columnar storage, zero-copy
**Plain:** PyArrow gives Python a common way to hold tables column by column, so different data tools can pass them around quickly.
**Simple:** A standard shipping container: ship, train and truck move it without unpacking what is inside.

### SciPy
**Meaning:** A Python library built on NumPy with routines for statistics, optimization, linear algebra, sparse matrices, signal processing and more. Data work often uses it for hypothesis tests, distributions and curve fitting.
**Usage:** "Use scipy.stats for the t-test instead of writing the formula yourself."
**Related:** NumPy, statsmodels, scikit-learn, sparse matrix
**Plain:** SciPy is a toolbox of ready-made math and statistics functions for Python.
**Simple:** A workshop drawer full of tested tools, so nobody has to forge their own hammer.

### statsmodels
**Meaning:** A Python library for statistical modeling, such as linear and logistic regression, time series models and hypothesis tests. Unlike scikit-learn, it focuses on inference and reports coefficients with standard errors, p-values and confidence intervals.
**Usage:** "Fit it in statsmodels, the analysts want p-values and not just predictions."
**Related:** linear regression, p-value, confidence interval, scikit-learn
**Plain:** This library helps explain how things in data are related and how sure you can be about it.
**Simple:** It not only says bigger flats cost more, but also how much per square meter and how certain that figure is.

### Matplotlib
**Meaning:** The long-standing Python plotting library for line, bar, scatter and many other charts, with detailed control over every element. pandas plotting and Seaborn build on it, and it is widely used in notebooks and reports.
**Usage:** "Seaborn made the chart, but I fix the axis labels with Matplotlib."
**Related:** Seaborn, Plotly, histogram, Jupyter Notebook
**Plain:** Matplotlib draws charts from numbers in Python and lets you adjust nearly every detail.
**Simple:** Graph paper and a set of pens: anything can be drawn, but you place the titles and labels yourself.

### Seaborn
**Meaning:** A Python library on top of Matplotlib that draws statistical charts directly from DataFrames, such as distributions, box plots and heatmaps. It handles grouping by color and adds summaries with sensible default styling.
**Usage:** "A Seaborn pairplot shows at a glance which features move together."
**Related:** Matplotlib, heatmap, box plot, correlation matrix
**Plain:** Seaborn makes good-looking charts about patterns in data with very little code.
**Simple:** Say show heights by age group, and you get a finished chart without drawing each box yourself.

### Plotly
**Meaning:** A graphing library that produces interactive, browser-based charts with hovering, zooming and filtering from Python and other languages. It is used in notebooks, exported HTML reports and dashboards, often together with Dash.
**Usage:** "Make it a Plotly chart so the product team can zoom into the spike."
**Related:** Dash, Matplotlib, Altair, dashboard
**Plain:** Plotly creates charts you can touch: point at a bar to see its value or zoom into a period.
**Simple:** A digital map you can zoom and tap, compared with a printed one.

### Altair (Vega-Lite)
**Meaning:** A Python charting library where you declare which columns map to position, color, size and so on, instead of drawing shapes step by step. It generates Vega-Lite specifications that render interactively in the browser.
**Usage:** "In Altair I just encode date on x, sales on y and region as color."
**Related:** Vega-Lite, declarative programming, Plotly, visualization
**Plain:** You describe what the chart should show, and the library works out how to draw it.
**Simple:** Ordering a cake by saying flavor and size, without telling the baker how to mix the dough.

### Streamlit
**Meaning:** A Python framework that turns a script into an interactive web app with widgets, tables and charts, without writing front-end code. The script reruns on interaction, so caching matters for slow loading steps.
**Usage:** "Wrap the forecast in a Streamlit app so sales can try different budgets themselves."
**Related:** Gradio, Dash, dashboard, caching
**Plain:** Streamlit lets someone who knows Python build a simple web page with buttons and charts on top of their analysis.
**Simple:** Turning a calculation in your notebook into a small online calculator with sliders for your colleagues.

### Gradio
**Meaning:** A Python library that puts a web interface around a function or model by declaring its input and output components, such as text boxes, images or audio. It is popular for demos and for collecting quick feedback.
**Usage:** "Spin up a Gradio demo so reviewers can upload images and see the classifier's answer."
**Related:** Streamlit, Hugging Face Spaces, inference, demo app
**Plain:** Gradio quickly makes a small web page where people can try out an AI model without installing anything.
**Simple:** A test counter in a shop: drop in a photo and see right away what the model says about it.

### Dash
**Meaning:** A Python framework from the makers of Plotly for building analytical web apps. You define a layout of components and callbacks that update charts and tables when a user changes an input, without writing JavaScript.
**Usage:** "The dashboard is a Dash app, so add a callback for the new region filter."
**Related:** Plotly, callback, Streamlit, dashboard
**Plain:** Dash is used to build interactive data pages in Python, where picking an option updates the charts.
**Simple:** A control panel where turning the year dial redraws all the graphs beside it.

### JupyterLab
**Meaning:** The browser-based workspace of Project Jupyter that combines notebooks, a file browser, terminals and text editors in tabs, with extensions for more tools. It is a common setup for data work, locally or on a remote server.
**Usage:** "Open a terminal inside JupyterLab and install the package on that server."
**Related:** Jupyter Notebook, notebook kernel, IDE, notebook
**Plain:** JupyterLab is a working area in your web browser where you write code, see results and manage files in one place.
**Simple:** A desk with your notebook, folders and calculator all within reach instead of in separate rooms.

### notebook kernel (IPython kernel)
**Meaning:** The separate process that executes a notebook's cells and keeps variables and imported libraries in memory between them. Restarting it clears that state, and choosing the wrong kernel often explains a package that is installed but not found.
**Usage:** "The kernel died while loading the file, we probably ran out of memory."
**Related:** JupyterLab, virtual environment, restart and run all, out-of-order cells
**Plain:** The kernel is the engine behind a notebook. It runs your code and remembers what you have created so far.
**Simple:** A calculator's memory: numbers stay stored until you switch it off, even if you erase your written notes.

### restart and run all
**Meaning:** Restarting the notebook kernel and executing every cell from top to bottom. It proves the notebook works from a clean state, without leftover variables or cells run in a different order.
**Usage:** "Restart and run all before you share it, I got an undefined variable on my side."
**Related:** out-of-order cells, notebook kernel, reproducibility, notebook to script
**Plain:** You wipe the notebook's memory and run everything again from the start to check that it still works.
**Simple:** Cooking your written recipe again from an empty kitchen to see whether you forgot to write down a step.

### out-of-order cells (hidden notebook state)
**Meaning:** A notebook problem where cells were run in a different order than shown, or were edited or deleted after running, so memory holds values the visible code can't explain. Results then fail to reproduce for anyone else.
**Usage:** "It only works for you because of hidden state, that variable's cell was deleted."
**Related:** restart and run all, notebook kernel, reproducibility, reactive notebook
**Plain:** The notebook remembers things from earlier runs that you can no longer see, so what is on screen doesn't tell the whole story.
**Simple:** You salt the soup, then cross that line off the recipe. Your soup tastes fine, but nobody else's does.

### notebook to script (nbconvert, papermill)
**Meaning:** Turning exploratory notebooks into repeatable jobs: nbconvert exports a notebook to a plain script or report, and papermill runs a notebook with supplied parameters. For long-lived code, teams usually move the logic into tested modules.
**Usage:** "Run the weekly report with papermill and pass the date as a parameter."
**Related:** JupyterLab, automation, data pipeline, restart and run all
**Plain:** An experiment written in a notebook gets turned into something a computer can run on its own, again and again.
**Simple:** Turning your scribbled trial recipe into instructions a kitchen can follow every Monday without you.

### magic command (IPython magic, timeit)
**Meaning:** Special IPython commands starting with % for one line or %% for a whole cell, used in notebooks for tasks such as timing code with timeit, loading extensions or running shell commands. They are not standard Python.
**Usage:** "Put %%timeit on both versions and see which one is actually faster."
**Related:** notebook kernel, profiling, JupyterLab, IPython
**Plain:** Magic commands are handy shortcuts inside notebooks, for example to measure how long a piece of code takes.
**Simple:** A stopwatch button built into the notebook: press it and it runs your code and tells you the time.

### marimo (reactive notebook)
**Meaning:** An open source Python notebook that tracks which cells depend on which variables and reruns or marks them stale when something changes. Notebooks are stored as plain Python files, which helps with version control and running them as scripts or apps.
**Usage:** "In marimo, changing the threshold cell updates the chart below automatically."
**Related:** JupyterLab, out-of-order cells, reproducibility, notebook
**Plain:** It is a notebook that keeps itself up to date: change one value and everything calculated from it updates.
**Simple:** Like a spreadsheet, where editing one cell recalculates all the formulas that use it.

### conda (Anaconda, Miniconda)
**Meaning:** A package and environment manager that installs Python along with compiled libraries and other non-Python dependencies into isolated environments. Anaconda and Miniconda are distributions that ship it, and channel licensing terms are worth checking for company use.
**Usage:** "Create a conda environment for the project so its GPU libraries don't clash with the others."
**Related:** virtual environment, pip, dependency management, requirements pinning
**Plain:** Conda installs the tools a data project needs and keeps each project's set separate.
**Simple:** A separate toolbox per job, each stocked with exactly the versions that job needs.

### virtual environment for data science (venv, uv)
**Meaning:** An isolated set of installed packages for one project, created with tools such as venv or uv. It matters in data work because libraries like NumPy and PyTorch have tight version requirements, and the notebook must use that environment's kernel.
**Usage:** "Make a fresh environment with uv and register it as a Jupyter kernel."
**Related:** conda, requirements pinning, notebook kernel, dependency conflict
**Plain:** Each project gets its own private shelf of add-ons, so updating one project doesn't break another.
**Simple:** Two hobbies with separate craft boxes: new paint bought for one never replaces what the other relies on.

### requirements pinning (lock file)
**Meaning:** Recording the exact versions of all libraries, including indirect ones, so that an analysis or training run can be rebuilt later. Lock files from tools such as uv or Poetry also store hashes of the packages.
**Usage:** "Commit the lock file, a newer library version changed our model's scores."
**Related:** reproducibility, virtual environment, dependency management, random_state
**Plain:** You write down exactly which versions of the add-ons you used, so anyone can set up the same thing later.
**Simple:** A recipe naming the exact flour and oven setting, not just flour and a hot oven.

### pip install torch wheel (CUDA wheel)
**Meaning:** Choosing the prebuilt PyTorch package that matches your operating system and GPU platform, such as CPU only or a particular CUDA version. The wrong build often leaves the GPU unused, and the official install selector gives the right command.
**Usage:** "Torch says CUDA isn't available, you probably installed the CPU wheel."
**Related:** CUDA, GPU driver, Python wheel, virtual environment
**Plain:** A wheel is a ready-built software package. PyTorch has several, and you need the one that fits your graphics card.
**Simple:** Buying a charger: they all look similar, but only the one with the right plug powers your device.

### random_state
**Meaning:** The scikit-learn argument that seeds the random number generator used for steps such as shuffling, splitting or building trees. A fixed integer gives repeatable results, though other library versions or hardware can still differ.
**Usage:** "Set random_state on the split and the model, otherwise the score changes every run."
**Related:** random seed, reproducibility, train_test_split, cross-validation
**Plain:** Some steps involve chance. This setting makes the chance come out the same way each time you run the code.
**Simple:** A card shuffle you can replay: the same number always deals the same hands.

### fit, transform and predict
**Meaning:** The common scikit-learn method names: fit learns parameters from data, transform uses them to convert data, and predict produces outputs from a fitted model. Fitting on test data leaks information into the evaluation.
**Usage:** "Fit the scaler on the training set only, then just transform the test set."
**Related:** estimator, scikit-learn pipeline, data leakage, fit_transform
**Plain:** First the tool learns from examples, then it either reshapes data using what it learned or makes guesses about new cases.
**Simple:** A tailor takes measurements, cuts cloth to them, or estimates your size. The measuring has to happen first.

### scikit-learn pipeline (Pipeline, ColumnTransformer)
**Meaning:** An object that chains preprocessing steps and a model so they are fitted and applied together. ColumnTransformer applies different preparation to different columns. Used inside cross-validation, it keeps test folds from influencing preprocessing.
**Usage:** "Put imputation and encoding inside the pipeline, then we save one object for production."
**Related:** fit, transform and predict, data leakage, GridSearchCV, preprocessing
**Plain:** All the steps of preparing data and making a prediction are packed into one unit that always runs in the same order.
**Simple:** A coffee machine that grinds, measures and brews at one button, so no step gets skipped or done differently.

### train_test_split
**Meaning:** A scikit-learn function that randomly divides data into a training part and a test part. The stratify argument keeps class shares similar. Random splitting is wrong for time series or when related rows must stay together.
**Usage:** "Use train_test_split with stratify on the label, the positive class is tiny."
**Related:** cross-validation, data leakage, random_state, stratified sampling
**Plain:** It sets some examples aside that the model never sees while learning, so you can test it fairly afterwards.
**Simple:** A teacher keeps some questions out of the practice sheets to use in the exam.

### GridSearchCV
**Meaning:** A scikit-learn class that tries every combination in a given grid of hyperparameters, scores each with cross-validation and can refit the best one on all the training data. The number of fits grows quickly with each added parameter.
**Usage:** "GridSearchCV over depth and learning rate, but keep the grid small or it runs all night."
**Related:** hyperparameter tuning, cross-validation, random search, scikit-learn pipeline
**Plain:** It automatically tests many settings of a model and reports which one worked best on held-back data.
**Simple:** Baking a cake at every pairing of three temperatures and three times, then keeping the best one.

### ConvergenceWarning
**Meaning:** A scikit-learn warning that an iterative solver hit its limit before the solution settled. Typical remedies are scaling the features, raising max_iter, adjusting regularization or choosing another solver.
**Usage:** "That ConvergenceWarning goes away once you standardize the inputs."
**Related:** feature scaling, optimizer, logistic regression, regularization
**Plain:** The program was still improving its answer step by step when it ran out of allowed steps, so the result may not be final.
**Simple:** A hiker told to stop after 100 steps, even though the bottom of the valley is still further down.

### pickle (joblib)
**Meaning:** Python's built-in format for saving objects such as trained models, with joblib as a variant suited to large arrays. Loading a pickle can run arbitrary code, so only load trusted files, and expect breakage across library versions.
**Usage:** "Don't unpickle a model someone emailed you, ask for a safer format."
**Related:** model serialization, safetensors, ONNX, deserialization
**Plain:** Pickle stores a program's objects in a file so they can be loaded again. A file from a stranger can do harm.
**Simple:** A parcel that unpacks itself: handy from a friend, risky from an unknown sender.

### Pydantic (data validation models)
**Meaning:** A Python library where classes with type hints validate and convert incoming data, raising clear errors for bad input. In data and AI work it checks records, configuration and structured output from language models.
**Usage:** "Parse the model's JSON into a Pydantic class and retry if validation fails."
**Related:** structured output, JSON Schema, type hints, Pandera
**Plain:** Pydantic checks that incoming information has the expected shape, such as a number where a number belongs.
**Simple:** A doorman checking each form for missing or wrong fields before it reaches the office.

### Pandera
**Meaning:** A Python library for declaring schemas for DataFrames, with column types, allowed ranges, uniqueness and custom checks. Data is validated at pipeline boundaries so bad input fails loudly instead of corrupting results.
**Usage:** "Add a Pandera schema so a negative quantity stops the job right at load time."
**Related:** data validation, Pydantic, schema, data quality
**Plain:** You write rules for what a table may contain, and the program complains when the data breaks them.
**Simple:** A checklist at a warehouse gate: every delivery needs a positive count and a known item number.

### Faker (fake data generator)
**Meaning:** A library that generates made-up but realistic looking names, addresses, emails and other values. It is used to fill test databases and demos without exposing real personal data, but it doesn't reproduce real statistical relationships.
**Usage:** "Seed Faker and generate a few thousand customers for the test database."
**Related:** synthetic data, test fixture, random seed, data anonymization
**Plain:** Faker invents pretend people and details, so software can be tried out without using anyone's real information.
**Simple:** Stage money for a film: it looks right on screen but belongs to nobody.

### array slicing
**Meaning:** Selecting part of an array by start, stop and step along each dimension. In NumPy a basic slice is usually a view of the same memory, so changing it changes the original unless you copy it.
**Usage:** "Slice off the last column as the label and copy it if you plan to modify it."
**Related:** fancy indexing, view, ndarray, stride and memory layout
**Plain:** Slicing takes a section of a list or grid of numbers, such as the first ten rows.
**Simple:** Looking at a wall through a window frame. Paint what you see through it, and the wall itself changes.

### axis (axis 0, axis 1)
**Meaning:** A numbered dimension of an array or DataFrame along which an operation runs. In a two-dimensional table, summing over axis 0 collapses the rows and gives one result per column, while axis 1 gives one result per row.
**Usage:** "You want the mean per sample, so that's axis 1, not axis 0."
**Related:** ndarray, shape, broadcasting, reduction
**Plain:** An axis is a direction in a table: down the rows or across the columns.
**Simple:** Adding a grade grid downwards gives a total per subject. Adding across gives a total per student.

### fancy indexing
**Meaning:** Selecting array elements with a list or array of positions, in any order and with repeats, instead of a plain slice. In NumPy it returns a copy rather than a view, which costs memory on large selections.
**Usage:** "Use fancy indexing with the shuffled indices to build each batch."
**Related:** array slicing, boolean mask, ndarray, mini-batch
**Plain:** You hand the computer a list of positions, and it fetches exactly those items for you.
**Simple:** Asking for books number 7, 2 and 7 again from a shelf, and getting them copied in that order.

### stride and memory layout (row-major, column-major)
**Meaning:** How a multidimensional array maps onto linear memory: strides give the byte steps per dimension. Row-major keeps rows contiguous and column-major keeps columns contiguous, and walking along the contiguous direction is much faster.
**Usage:** "The transpose only changed the strides, make it contiguous before passing it to that routine."
**Related:** ndarray, cache locality, array slicing, transpose
**Plain:** A table is stored in the computer as one long line of numbers. The order in that line affects how fast it can be read.
**Simple:** Reading a book line by line is quick. Reading the first word of every line on every page means constant jumping.

### global interpreter lock in data work (GIL)
**Meaning:** The lock in standard CPython that lets only one thread run Python bytecode at a time. Pure Python number crunching therefore gains little from threads, though many NumPy operations release the lock. Newer free-threaded builds can run without it.
**Usage:** "Threads won't help that parsing loop because of the GIL, use processes instead."
**Related:** multiprocessing, multithreading, vectorized operation, CPython
**Plain:** In the usual version of Python, a rule lets only one worker at a time execute Python code, even on a computer with many cores.
**Simple:** Four cooks but one knife for chopping. They can still watch separate pots, but only one chops at a time.

### multiprocessing (process pool)
**Meaning:** Running data preparation in several separate Python processes, each with its own interpreter and memory, to use multiple cores. Inputs and results are usually pickled between them, so it pays off when the computation outweighs that transfer cost.
**Usage:** "Give each file to a process pool worker, the text cleaning is pure Python."
**Related:** global interpreter lock, multithreading, data loader, pickle
**Plain:** The program starts several copies of Python that each handle part of the data at the same time.
**Simple:** Several clerks at separate desks. They work in parallel, but papers must be carried back and forth between them.

### multithreading
**Meaning:** Running several threads in one data process. In Python it mainly speeds up waiting work such as downloads and file reads, while numeric libraries like NumPy use their own native threads for heavy math. Too many thread layers can oversubscribe the cores.
**Usage:** "Fetch the API pages with a thread pool, but cap the BLAS threads during training."
**Related:** global interpreter lock, multiprocessing, thread pool, data loader
**Plain:** Multithreading lets one program juggle several tasks, such as waiting for many downloads at once, while some math tools use it to calculate faster.
**Simple:** Starting ten downloads and letting them all arrive together, instead of waiting for each one before asking for the next.

### Numba
**Meaning:** A just-in-time compiler that turns numeric Python functions, especially loops over NumPy arrays, into fast machine code when decorated. It supports only a subset of Python and NumPy, and the first call includes compile time.
**Usage:** "That custom loop can't be vectorized nicely, so decorate it with Numba's njit."
**Related:** just-in-time compilation, NumPy, Cython, vectorized operation
**Plain:** Numba translates slow Python math code into instructions the processor runs much faster.
**Simple:** Instead of translating a speech sentence by sentence every time, you translate it once and read the finished version.

### Cython
**Meaning:** A language close to Python, with optional C type declarations, that compiles into C or C++ extension modules. Many data libraries use it for fast inner loops, and developers use it to wrap existing C code.
**Usage:** "The build failed compiling a Cython extension, we need a compiler or a prebuilt wheel."
**Related:** extension module, Numba, Python wheel, NumPy
**Plain:** Cython lets programmers write code that looks like Python but is turned into a much faster form before it runs.
**Simple:** A prefabricated part built ahead in a factory, then snapped into your Python project.

### R language (R programming)
**Meaning:** A programming language and environment designed for statistics and graphics, with a large package collection on CRAN. Analysts and researchers use it for modeling, experiment analysis and reports, and it can work alongside Python.
**Usage:** "The biostatistics team writes in R, so we expose the data as Parquet for them."
**Related:** tidyverse, RStudio, CRAN, data frame
**Plain:** R is a programming language made for working with statistics and drawing charts.
**Simple:** A lab built for measuring things: you can do other work there, but the instruments are made for analysis.

### tidyverse (dplyr, ggplot2)
**Meaning:** A collection of R packages sharing a common design, including dplyr for transforming tables and ggplot2 for building charts in layers. It works best with tidy data, where each variable is a column and each observation a row.
**Usage:** "Use dplyr to group and summarize, then pipe the result into ggplot2."
**Related:** R language, tidy data, data frame, groupby
**Plain:** The tidyverse is a matching set of add-ons for R that makes cleaning data and drawing charts easier.
**Simple:** A kitchen set where every pot, lid and tray fits together.

### RStudio and Quarto
**Meaning:** RStudio is a widely used development environment for R. Quarto is a publishing system that combines text with R, Python or other code and renders it into reports, slides or websites, so figures are regenerated from the data.
**Usage:** "Write the monthly report in Quarto so the numbers update when the data does."
**Related:** R language, JupyterLab, literate programming, reproducibility
**Plain:** RStudio is the workspace for writing R code. Quarto turns writing plus code into finished documents.
**Simple:** A report where the charts redraw themselves from new figures, so nobody pastes screenshots by hand.

### Julia
**Meaning:** A high-level, just-in-time compiled language built for numerical computing, where type-specialized code can approach C speed. In data work it appears in simulation, optimization and custom models where Python would need a second language for speed.
**Usage:** "We wrote the optimizer in Julia so the inner loop didn't need C."
**Related:** just-in-time compilation, multiple dispatch, Python, MATLAB
**Plain:** Julia is a programming language that aims to be easy to write and fast at heavy math.
**Simple:** A bicycle that rides as easily as a city bike but keeps up with a racing bike on the math stretch.

### SAS and SPSS
**Meaning:** Commercial statistics packages: SAS with its own programming language, SPSS with a menu-driven interface and syntax. They remain in use in areas such as clinical research, government, banking and social science, and their files often need converting.
**Usage:** "The survey arrives as an SPSS file, read it with pandas and keep the value labels in mind."
**Related:** R language, statistics, Excel, data migration
**Plain:** These are paid programs for analyzing data with statistics, long used by large organizations and researchers.
**Simple:** An established office machine: not the newest, but whole departments have built their routines around it.

### MATLAB
**Meaning:** A commercial language and environment from MathWorks for matrix-based computing, with toolboxes for signal processing, control, statistics and more. Data teams mostly meet it in engineering and research code that needs to be read or ported.
**Usage:** "The original feature extraction is in MATLAB, we're porting it to NumPy, watch the indexing."
**Related:** NumPy, Julia, matrix, one-based indexing
**Plain:** MATLAB is a paid program for calculating with tables of numbers, common in engineering and teaching.
**Simple:** A powerful scientific calculator that counts list positions from 1, while Python counts from 0.

### Excel (spreadsheet)
**Meaning:** The spreadsheet program where much business data begins and ends. Data work must watch for automatic type conversion, such as codes turned into dates or lost leading zeros, as well as merged cells, hidden rows and row limits.
**Usage:** "Ask for the raw export, Excel turned half the product codes into dates."
**Related:** read_csv, data cleaning, pivot table, dtype
**Plain:** Excel is a program for tables and calculations. It sometimes changes what you typed because it guesses the meaning.
**Simple:** Type a part number like 3-12 and it may appear as a date in March or December.

### SQL
**Meaning:** Structured Query Language, which analysts and data scientists use to filter, join and aggregate data where it lives, usually in a warehouse. Doing heavy reduction there means only a small result has to be moved into Python.
**Usage:** "Do the joins and daily totals in SQL, then pull just the aggregate into pandas."
**Related:** data warehouse, window function, groupby, DuckDB
**Plain:** SQL is the language for asking databases questions, such as how many orders came in last week.
**Simple:** Asking the archivist for a monthly total instead of having every file carried to your desk.

### web scraping
**Meaning:** Automatically collecting content from web pages to build datasets for analysis or model training. It involves parsing HTML or driving a browser, respecting terms, robots rules, rate limits, copyright and privacy law, and cleaning the messy result.
**Usage:** "Check whether they offer an API before we write a scraper."
**Related:** crawler, data collection, HTML parsing, training data
**Plain:** A program visits web pages and copies the information you need, instead of a person doing it by hand.
**Simple:** Noting prices from many online shops into one table, with a helper that does the clicking and copying politely.

### API pagination in data pulls
**Meaning:** Fetching a large result that an API returns in pages, by following page numbers or cursors until none remain. Data pulls must handle rate limits, retries and records that shift between requests, or rows get missed or duplicated.
**Usage:** "We only got the first hundred records, the script never follows the next cursor."
**Related:** rate limit, cursor, retry, drop_duplicates
**Plain:** A service hands out long lists in small portions. Your program has to keep asking until it has them all.
**Simple:** Search results spread over many pages: stopping at page one means missing most of them.

### Hugging Face Datasets
**Meaning:** A Python library for loading datasets from the Hugging Face Hub or local files, processing them with map and filter, and caching them in Arrow format. Streaming mode iterates over large datasets without downloading everything first.
**Usage:** "Load it in streaming mode, the full corpus won't fit on this disk."
**Related:** Hugging Face Hub, PyArrow, tokenization, data loader
**Plain:** This tool fetches ready-made collections of examples for training AI and gets them into shape.
**Simple:** Watching a film as it streams instead of downloading the whole file before you can start.

### memory mapping (memmap)
**Meaning:** Accessing an array in a file as if it were in memory, for example with NumPy memmap, while the operating system loads only the parts you touch. It helps with datasets larger than RAM, though random access can be slow.
**Usage:** "Memory-map the embeddings file so all workers read it without loading separate copies."
**Related:** memory footprint, chunked reading, PyArrow, virtual memory
**Plain:** A program can treat a big file on disk like data already loaded, and only the needed pieces are actually fetched.
**Simple:** Using a huge atlas by opening just the page you need, not copying every map onto your desk.

### memory footprint
**Meaning:** The amount of RAM or GPU memory a dataset or model occupies while in use. A table in pandas can take several times its file size, and intermediate copies add more, so dtypes, column selection and chunking matter.
**Usage:** "Check the footprint with memory_usage deep, the text columns are eating most of it."
**Related:** dtype, category dtype, chunked reading, out-of-memory error
**Plain:** It is how much working memory your data takes up, which is often far more than the file on disk suggests.
**Simple:** A flat-packed tent fits in a bag but fills the whole living room once set up.

### progress bar (tqdm)
**Meaning:** A display of how far a loop or download has got, with speed and estimated time left. In Python data work tqdm adds one by wrapping an iterable, which helps decide whether to wait, optimize or stop a long run.
**Usage:** "Wrap the loop in tqdm so we can see whether it'll finish before lunch."
**Related:** training loop, logging, profiling, iterator
**Plain:** It is the moving bar that shows how much of a long task is done and roughly how long is left.
**Simple:** The countdown on a washing machine that tells you whether there is time for a walk.
