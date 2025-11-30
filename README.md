ETL with Excel, Python and Postgresql:

In this project, I used data from Kaggle. I normalized and cleaned the data in Python using the following packages:

import pandas as pd
import numpy as np
import psycopg2
from psycopg2 import sql
from psycopg2.extras import execute_values
from datetime import datetime


Finally, I stored the processed data back into PostgreSQL.
