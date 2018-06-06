Welcome to the Python_codes wiki!

# We are setting the variables here
hrs = input('Enter Hours:')
std_hrs = float(40)
h = float(hrs)
rate = float(10.5)
overtime_hours = float(h - std_hrs)
overtime_rate = float(rate * 1.5)

# This is where the actual computation happens

if h <= 40.0 :
    pay = h*rate
elif h > 40.0 :
    pay = (std_hrs*rate)+(overtime_hours*overtime_rate)
print("Pay:", pay)