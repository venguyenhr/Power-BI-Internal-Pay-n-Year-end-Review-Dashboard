# Synthetic Dataset Generation (Python)

To make this project more realistic and closer to an actual HR compensation review process, I decided to generate a fully synthetic dataset using Python instead of using publicly available datasets.

The dataset was designed to simulate a mid-to-large size company with approximately 500 employees across multiple:

* Industries
* Functions
* Job levels
* Compensation structures
* Performance ratings
* Salary review scenarios

The generation logic also included several business rules commonly used in Compensation & Benefits processes, such as:

* Compa ratio calculation
* Market benchmarking (P25 / P50 / P75)
* Merit increase matrix
* Promotion adjustment logic
* Market catch-up allocation
* Budget impact simulation
* Salary range positioning

The purpose of building the dataset manually was to better understand:

* HR compensation data structure
* Workforce planning logic
* Compensation review processes
* Relationships between performance, market competitiveness, and salary decisions

Below is the Python code used to generate the synthetic HR salary review dataset for this project.

---

```python
import pandas as pd
import numpy as np
import random

# ==========================================
# 1. CONFIGURATION & NAME GENERATION
# ==========================================
num_hc = 500

industries = ['Food', 'Retail', 'Manufacturing', 'Tech']

functions = [
    'Sales',
    'Marketing',
    'Operations',
    'HR',
    'IT',
    'Finance',
    'Management'
]

job_levels = [
    'Officer',
    'Specialist',
    'Manager',
    'Senior Manager',
    'Director',
    'Management'
]

def generate_vn_name():
    last_names = ['Nguyen', 'Tran', 'Le', 'Pham', 'Hoang', 'Huynh', 'Phan', 'Vu', 'Dang', 'Bui']
    middle_names = ['Van', 'Thi', 'Minh', 'Duc', 'Hoang', 'Ngoc', 'Anh', 'Gia']
    first_names = ['Anh', 'Binh', 'Chi', 'Dung', 'Giang', 'Hoa', 'Hung', 'Khanh',
                   'Linh', 'Minh', 'Nam', 'Phuc', 'Quang', 'Son', 'Thanh', 'Tuan',
                   'Viet', 'Yen']

    return f"{random.choice(last_names)} {random.choice(middle_names)} {random.choice(first_names)}"

# ==========================================
# 2. GENERATE DIM_EMPLOYEE
# ==========================================
data_emp = []

for i in range(1, num_hc + 1):

    emp_id = f"E{i:04d}"

    level = random.choices(
        job_levels,
        weights=[35, 30, 15, 10, 6, 4]
    )[0]

    if level == 'Officer':
        birth_year = random.randint(1998, 2003)
        pc = random.randint(47, 48)

    elif level == 'Specialist':
        birth_year = random.randint(1993, 1999)
        pc = random.randint(48, 49)

    elif level == 'Manager':
        birth_year = random.randint(1988, 1994)
        pc = random.randint(49, 50)

    elif level == 'Senior Manager':
        birth_year = random.randint(1983, 1989)
        pc = random.randint(51, 52)

    elif level == 'Director':
        birth_year = random.randint(1975, 1985)
        pc = random.randint(53, 54)

    else:
        birth_year = random.randint(1970, 1980)
        pc = 55

    dob = f"{random.randint(1, 28)}-{random.choice(['Jan', 'Mar', 'May', 'Jul', 'Aug', 'Oct', 'Dec'])}-{birth_year}"

    industry = random.choice(industries)

    if industry == 'Tech':
        function = random.choices(
            functions,
            weights=[5, 5, 10, 5, 65, 5, 5]
        )[0]
    else:
        function = random.choices(
            functions,
            weights=[35, 15, 30, 10, 2, 5, 3]
        )[0]

    gender = 'Female' if random.random() < 0.685 else 'Male'

    player_status = 'Key Player' if random.random() < 0.20 else 'Player'

    data_emp.append([
        emp_id,
        generate_vn_name(),
        gender,
        dob,
        industry,
        function,
        pc,
        level,
        player_status
    ])

df_emp = pd.DataFrame(
    data_emp,
    columns=[
        'Employee_ID',
        'Employee_Name',
        'Gender',
        'Date_of_Birth',
        'Industry',
        'Function',
        'Position_Class',
        'Job_Level',
        'Player_Status'
    ]
)

# ==========================================
# 3. BUSINESS RULES
# ==========================================

# Head of Industry Assignment
df_emp['Is_Head_of_Industry'] = 'N'

for ind in industries:
    heads = df_emp[
        (df_emp['Industry'] == ind) &
        (df_emp['Function'] == 'Management')
    ].sort_values(
        'Position_Class',
        ascending=False
    )

    if not heads.empty:
        df_emp.loc[heads.index[0], 'Is_Head_of_Industry'] = 'Y'

# Compensation Planner Assignment
hr_planners = df_emp[
    (df_emp['Function'] == 'HR') &
    (df_emp['Position_Class'] >= 49)
]['Employee_ID'].tolist()

df_emp['Comp_Planner'] = [
    random.choice(hr_planners) if hr_planners else 'E0001'
    for _ in range(num_hc)
]

# ==========================================
# 4. FACT_SALARY_RAW (PRE-REVIEW)
# ==========================================

phone_map = {
    47:300000,
    48:300000,
    49:500000,
    50:500000,
    51:800000,
    52:800000,
    53:1500000,
    54:1500000,
    55:2000000
}

bonus_range = {
    'Officer': (0.06, 0.08),
    'Specialist': (0.08, 0.12),
    'Manager': (0.12, 0.16),
    'Senior Manager': (0.16, 0.20),
    'Director': (0.20, 0.25),
    'Management': (0.25, 0.30)
}

incentive_map = {
    'Officer': 60e6,
    'Specialist': 120e6,
    'Manager': 120e6,
    'Senior Manager': 180e6,
    'Director': 240e6,
    'Management': 300e6
}

data_raw = []

for idx, row in df_emp.iterrows():

    pc = row['Position_Class']
    level = row['Job_Level']

    base_salary = int(
        (pc - 43)**2 * 4500000 +
        random.randint(5000000, 15000000)
    )

    phone_allowance = phone_map[pc]

    gasoline_allowance = (
        1500000
        if row['Function'] in ['Sales', 'Operations']
        else 0
    )

    responsibility_allowance = round(
        (
            base_salary * random.uniform(0.05, 0.15)
            if random.random() < 0.15
            else 0
        ) / 500000
    ) * 500000

    bonus_pct = 0
    annual_incentive = 0

    if row['Function'] == 'Sales':
        annual_incentive = incentive_map.get(level, 60e6)

    else:
        low, high = bonus_range.get(level, (0.05, 0.05))
        bonus_pct = round(random.uniform(low, high), 2)

    data_raw.append([
        row['Employee_ID'],
        base_salary,
        730000,
        phone_allowance,
        gasoline_allowance,
        500000 if gasoline_allowance == 0 else 0,
        responsibility_allowance,
        bonus_pct,
        annual_incentive
    ])

df_raw = pd.DataFrame(
    data_raw,
    columns=[
        'Employee_ID',
        'Base_Salary_Monthly',
        'Allowance_Meal',
        'Allowance_Phone',
        'Allowance_Gasoline',
        'Allowance_Parking',
        'Allowance_Responsibility',
        'Annual_Bonus_Pct',
        'Annual_Incentive_Fixed'
    ]
)

# ==========================================
# 5. MARKET BENCHMARK & PERFORMANCE RATING
# ==========================================

market_list = []

for ind in industries:

    for pc in range(47, 56):

        benchmark_pct = (
            0.07 if pc <= 48 else
            (0.10 if pc <= 49 else
            (0.14 if pc <= 50 else
            (0.18 if pc <= 52 else
            (0.22 if pc <= 54 else 0.27))))
        )

        avg_base = (
            (pc - 43)**2 * 4500000 +
            10000000
        )

        p50 = (
            (avg_base * 13) +
            (1200000 * 12) +
            (avg_base * 13 * benchmark_pct)
        ) * (
            1.25 if ind == 'Tech' else 1.0
        )

        market_list.append([
            pc,
            ind,
            p50 * 0.8,
            p50,
            p50 * 1.2
        ])

df_mkt = pd.DataFrame(
    market_list,
    columns=[
        'Position_Class',
        'Industry',
        'Market_P25',
        'Market_P50',
        'Market_P75'
    ]
)

rating_list = [
    [
        eid,
        random.randint(1, 5),
        random.randint(1, 5),
        random.randint(1, 5)
    ]
    for eid in df_emp['Employee_ID']
]

df_rating = pd.DataFrame(
    rating_list,
    columns=[
        'Employee_ID',
        'Progress_in_Job',
        'People_Goals',
        'Business_Goals'
    ]
)

df_rating['Final_Performance_Rating'] = round(
    df_rating['Progress_in_Job'] * 0.4 +
    df_rating['People_Goals'] * 0.2 +
    df_rating['Business_Goals'] * 0.4
)

# ==========================================
# 6. FACT_SALARY_REVIEW
# ==========================================

df_core = (
    df_emp
    .merge(df_raw, on='Employee_ID')
    .merge(df_rating, on='Employee_ID')
    .merge(df_mkt, on=['Position_Class', 'Industry'])
)

catchup_selected = random.sample(
    range(num_hc),
    int(num_hc * 0.37)
)

def calculate_review(idx, row):

    # PRE-REVIEW CALCULATION
    total_allow_pre = (
        row['Allowance_Meal'] +
        row['Allowance_Phone'] +
        row['Allowance_Gasoline'] +
        row['Allowance_Parking'] +
        row['Allowance_Responsibility']
    )

    if row['Function'] == 'Sales':

        bonus_amt_pre = 0

        incentive_pre = row['Annual_Incentive_Fixed']

        total_cash_pre = (
            (row['Base_Salary_Monthly'] * 13) +
            (total_allow_pre * 12) +
            incentive_pre
        )

    else:

        bonus_amt_pre = int(
            row['Base_Salary_Monthly'] *
            13 *
            row['Annual_Bonus_Pct']
        )

        incentive_pre = 0

        total_cash_pre = (
            (row['Base_Salary_Monthly'] * 13) +
            (total_allow_pre * 12) +
            bonus_amt_pre
        )

    compa_pre = total_cash_pre / row['Market_P50']

    band_pre = (
        'Low' if compa_pre < 0.88 else
        ('Mid' if compa_pre <= 1.05 else 'High')
    )

    # INCREASE MATRIX
    matrix = {
        'Low': {
            1:0,
            2:0,
            3:0.07,
            4:0.10,
            5:0.14
        },
        'Mid': {
            1:0,
            2:0,
            3:0.05,
            4:0.07,
            5:0.11
        },
        'High': {
            1:0,
            2:0,
            3:0.03,
            4:0.04,
            5:0.07
        }
    }

    merit_pct = matrix[band_pre].get(
        row['Final_Performance_Rating'],
        0
    )

    promo_flag = (
        'Y'
        if (
            row['Progress_in_Job'] >= 4 and
            row['People_Goals'] >= 4 and
            row['Final_Performance_Rating'] >= 4
        )
        else 'N'
    )

    promo_inc_pct = (
        round(random.uniform(0.10, 0.25), 2)
        if promo_flag == 'Y'
        else 0
    )

    market_inc_pct = (
        round(random.uniform(0.02, 0.05), 2)
        if (
            idx in catchup_selected and
            compa_pre < 0.95 and
            row['Final_Performance_Rating'] >= 3
        )
        else 0
    )

    total_inc_pct = (
        merit_pct +
        promo_inc_pct +
        market_inc_pct
    )

    # POST-REVIEW CALCULATION
    pc_post = (
        row['Position_Class'] + 1
        if (
            promo_flag == 'Y' and
            row['Position_Class'] < 55
        )
        else row['Position_Class']
    )

    base_post = int(
        row['Base_Salary_Monthly'] *
        (1 + total_inc_pct)
    )

    if pc_post <= 48:
        level_post = 'Officer'

    elif pc_post <= 49:
        level_post = 'Specialist'

    elif pc_post <= 50:
        level_post = 'Manager'

    elif pc_post <= 52:
        level_post = 'Senior Manager'

    elif pc_post <= 54:
        level_post = 'Director'

    else:
        level_post = 'Management'

    phone_post = phone_map[pc_post]

    total_allow_post = (
        row['Allowance_Meal'] +
        phone_post +
        row['Allowance_Gasoline'] +
        row['Allowance_Parking'] +
        row['Allowance_Responsibility']
    )

    if row['Function'] == 'Sales':

        bonus_pct_post = 0
        bonus_amt_post = 0

        incentive_post = max(
            incentive_map.get(level_post, 0),
            row['Annual_Incentive_Fixed']
        )

        total_cash_post = (
            (base_post * 13) +
            (total_allow_post * 12) +
            incentive_post
        )

    else:

        low, high = bonus_range.get(level_post, (0.05, 0.05))

        bonus_pct_post = max(
            round(random.uniform(low, high), 2),
            row['Annual_Bonus_Pct']
        )

        bonus_amt_post = int(
            base_post * 13 * bonus_pct_post
        )

        incentive_post = 0

        total_cash_post = (
            (base_post * 13) +
            (total_allow_post * 12) +
            bonus_amt_post
        )

    compa_post = total_cash_post / row['Market_P50']

    band_post = (
        'Low' if compa_post < 0.88 else
        ('Mid' if compa_post <= 1.05 else 'High')
    )

    return pd.Series([
        2025,
        row['Position_Class'],
        row['Base_Salary_Monthly'],
        total_allow_pre,
        row['Annual_Bonus_Pct'],
        bonus_amt_pre,
        incentive_pre,
        total_cash_pre,
        compa_pre,
        band_pre,
        promo_flag,
        merit_pct,
        market_inc_pct,
        promo_inc_pct,
        total_inc_pct,
        pc_post,
        base_post,
        total_allow_post,
        bonus_pct_post,
        bonus_amt_post,
        incentive_post,
        total_cash_post,
        compa_post,
        band_post
    ])

# ==========================================
# 7. FINAL REVIEW TABLE
# ==========================================

cols_review = [
    'Review_Year',
    'PC_Pre',
    'Base_Salary_Monthly_Pre',
    'Total_Allowance_Monthly_Pre',
    'Annual_Bonus_Pct_Pre',
    'Annual_Bonus_Amt_Pre',
    'Annual_Incentive_Pre',
    'Total_Cash_Pre',
    'Compa_Ratio_Pre',
    'Compa_Band_Pre',
    'Promotion_Flag',
    'Merit_Increase_Pct',
    'Market_Catchup_Pct',
    'Promotion_Increase_Pct',
    'Total_Increase_Pct',
    'PC_Post',
    'Base_Salary_Monthly_Post',
    'Total_Allowance_Monthly_Post',
    'Annual_Bonus_Pct_Post',
    'Annual_Bonus_Amt_Post',
    'Annual_Incentive_Post',
    'Total_Cash_Post',
    'Compa_Ratio_Post',
    'Compa_Band_Post'
]

df_core[cols_review] = (
    df_core
    .reset_index()
    .apply(
        lambda x: calculate_review(x['index'], x),
        axis=1
    )
)

# ==========================================
# 8. EXPORT TO EXCEL
# ==========================================

filename = 'Salary_Review_Final_Validated.xlsx'

with pd.ExcelWriter(filename) as writer:

    df_emp.to_excel(
        writer,
        sheet_name='Dim_Employee',
        index=False
    )

    df_raw.to_excel(
        writer,
        sheet_name='Fact_Salary_Raw',
        index=False
    )

    df_mkt.to_excel(
        writer,
        sheet_name='Dim_PositionClass_Market',
        index=False
    )

    df_rating.to_excel(
        writer,
        sheet_name='Rating_Details',
        index=False
    )

    core_cols = ['Employee_ID'] + cols_review

    df_core[core_cols].to_excel(
        writer,
        sheet_name='Fact_Salary_Review',
        index=False
    )

print(f"Dataset successfully generated: {filename}")
```

---

### Dataset Output

The Python script exports multiple structured tables into Excel format, including:

* `Dim_Employee`
* `Fact_Salary_Raw`
* `Dim_PositionClass_Market`
* `Rating_Details`
* `Fact_Salary_Review`

These tables were later modeled and transformed in Power BI to build the final HR Compensation & Salary Review Dashboard.

