## Difference between For loop and While loop
## For loop
## for loop is defined as we know how many times it should repeat. 
## For Example :-
# for i in range(5): #as it will repeat 5 times.
#     print(i)
## this loop is used in: lists, marks, students etc... in real life examples 

# # while loop 
## It is defined as we don't know how many times it will repeat. 
## It is opposite from for Loop.
## if we give them a condition of any No. if it's true it runs and continues again when it become false it stops.
## FOR Example :-
# i = 1
# while i<= 10:
#     print(f"7 x {i} = {7 *i}")
#     i+=1

## Define :- append , insert , remove , pop
# flower = ["rose","sunflower","lily","jasmine","juhi"]
# print(flower)
# #  Append funtion refers to a data which is stored in variable can be changed by using .append function. It basically adds given
# #     varriable "lotus" at the end.
# # For Example :-
# flower.append("lotus")
# print(flower)
# #  Insert function refers to a data which is stored in varriable can be changed by using .insert fuction . It helps in getting word at the
# #     exact place where we want.
# # For example:-
# flower.insert(3,"aster")
# print(flower)
##  Remove function refers to a data which is in the varriable can be removed by using .remove function.
## For Example :-
# v = [6,7,8,9,10]
# v.remove(9)
# print(v)

# # Break , Continue & Pass
# # Break loop refers to any data which can be break by using break function or stops by finding it's given command. 
# for i in range (11,20):
#     if i ==14:
#         break
#     print(i)
# # Countinue loop refers to data which can continue after finding its command.
#     if i ==17:
#         continue
#     print(i)
# # Pass loop refers to 
#     if i <= 15:
#         pass
#     print(i)

## Nested loop
# marks = 90
# has_Id = True
# if marks  <= 40:
#     if has_Id:
#         print("access granted")
#     else:
#        print("Id required")
# else:
#    print("access denied")

# #output range
# numbers = [10,20,30,40]
# for i in range(len(numbers)):
#     if numbers[i]==30:
#         continue
#     print(numbers[i]) # Ans :- 10,20,30

#SECTION B CODING FUNDAMENTALS
#Even & Odd Counter 
# marks = (10,12,13,24,17,33,43,44,50)

# even_count = 0
# odd_count = 0
# sum_of_even_count = 0
# sum_of_odd_count = 0

# for i in marks:
#     if i % 2 == 0:
#         even_count += 1
#         sum_of_even_count += i

#     else:
#       odd_count += 1
#         sum_of_odd_count += i

# print(f"Even marks: {even_count}")
# print(f"odd marks: {odd_count}")
# print(f"total even marks : {even_count}")
# print(f"total odd marks : {odd_count}")


# Number Pattern
# for i in range  (1, 6):
#  print("*" * i)

# for i in range(5,0,-1):
#  print("*"*i)



# Student marks analyzer
# scores = [96,78,49,76,67,85,43,62]
# total = 0
# highest = 0
# lowest = scores[0]
# passing = 0
# above = 0

# for score in scores:
#     total += score
#     if score > highest:
    #     highest = score
    # if score >= 50:
    #     passing +=1
    # if score <= 50:
    #     lowest <= 50
    # if  score > 75:
    #     above +=1 

# average = total / len(scores)
# print(f"Total:{total}")
# print(f"Average:{average}")
# print(f"Highest:{highest}")
# print(f"passing:{passing}")
# print(f"lowest:{lowest}")
# print(f"above:{above}")


# Multiplication 7 tables
# for t in range(1,11):
#     print(f"7 x {t} = {7 * t}")

# Student Result Management System
# student_names = ["sara","ali","aman","hanan","zeba"]
# student_marks = [91,67,45,67,83,50]
# for i in range(5):
#     name = input(f"enter student name{i+1}:")
#     marks = int(input(f"enter marks of {name}:"))
# print("student name marks result")

# passed = 0
# failed = 0
# total_marks = 0

# for i in range(5):
    # if student_marks(i) >= 50:
    #     result = "pass"
    #     passed += 1
    # else:
    #     result + "fail"
    #     failed += 1 
