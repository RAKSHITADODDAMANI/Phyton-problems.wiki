# code -
//number of test cases
t=int(input("Enter the number of test cases"))

if((t>=1 and t<=100 )):

  for x in range(t):

   i=0

   a=int(input("Enter the number of stones in the first heap"))
  
   b=int(input("Enter the number of stones in the second heap"))
 
   c=int(input("Enter the number of stones in the third heap"))
  
   if(a>=0 and b>=0 and c>=0 and a<=100 and b<=100 and c<=100):
  
    while((b>=1 and c>=2)):
    
     i+=3
     b-=1
     c-=2
   
    while((a>=1 and b>=2)):
    
     i+=3
     a-=1
     b-=2

    print(i)

   else:

    print("Invalid input")

else:

    print("Invalid input")