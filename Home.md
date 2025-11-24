This wiki gives additional information about installing and running the Physician-RosteringPublic application.

# Full install procedure
Assuming you have Python installed.
## 1a) Install the requirements (for Python versions >3.10 but <3.14)
```bash
# Create and activate virtual environment
python -m venv venv
.\venv\Scripts\activate

# Install all requirements
pip install -r requirements.txt
```

## 1b) Install the requirements (for Python version 3.14)
```bash
# Install packages that work with Python 3.14+
pip install greenlet==3.1.1 holidays==0.69 psycopg2-binary==2.9.10 pycparser==2.22 python-dateutil==2.9.0.post0 six==1.17.0 SQLAlchemy==2.0.40 typing_extensions==4.13.0

# Install newer cffi version that's compatible with Python 3.14
pip install cffi --only-binary :all:

# Install mip without its dependencies to avoid build issues
pip install mip==1.15.0 --no-deps
```

## 2) Check that packages are installed
```bash
# Check installed packages
pip list
```

## 3) Test the application
```bash
python main.py
```

The solver will take about a minute to load the data after the solver has been triggered. The application is functional if you see this output:
```
created solver
solver.solve triggered
```