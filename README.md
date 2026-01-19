# grade_calculator.py
marks_input=input("Enter a no: ")
if marks_input.isdigit():
    marks=int(marks_input) 
    print("Valid number: ",marks) 
else:
    print("That's not a number!")


if marks >= 90:
            grade = "A"
            message = "Excellent! 🤩"
elif marks >= 80:
            grade = "B" 
            message = "Very Good! 😊"
elif marks >= 70:
            grade = "C"
            message = "Good! 🙂"
elif marks >= 60:
            grade = "D"
            message = "Pass 👍"
elif marks >= 50:
            grade = "E"
            message = "Just Passed 😅"
else:
            grade = "F"
            message = "Failed - Try Again 💪" 
# Check if marks are realistic
if marks < 0:
    print("Marks can't be negative!")
elif marks > 100:
    print("Marks can't be more than 100!")
else:
    # If we get here, marks are valid (0-100)
    print("Valid marks, let's calculate grade...")

print(f"\nYour Marks: {marks}")
print(f"Your Grade: {grade}")
print(f"Message: {message}")



