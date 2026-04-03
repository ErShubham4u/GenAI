# Step 1: Create virtual environment

py -m venv venv

# Step 2: Activate virtual environment

# 👉 For Linux / Mac
source venv/bin/activate

# 👉 For Windows (PowerShell)
venv\Scripts\Activate

# 👉 For Windows (CMD)
venv\Scripts\activate.bat

# Step 3: Install required package
pip install tiktoken

# Step 4: Save all installed dependencies
pip freeze > requirements.txt

# Step 5: Install dependencies from requirements.txt (on any machine)

# Make sure virtual environment is activated before running this
pip install -r requirements.txt

# Step 6: Verify installed packages
pip list
