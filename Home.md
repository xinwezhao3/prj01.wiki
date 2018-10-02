import math 
2  import sys 
3    
4  def prime(n): 
5      if n <= 1: 
6          return 0 
7      for i in range(3,int(math.sqrt(n)+1),2): 
8      #for i in range(2,n): 
9          if n%i == 0: 
10              return 0 
11      return 1 
12    
13  if __name__ == "__main__": 
14      n = 1000000 
15      a,b=1000,1002 
16      count =0 
17      for i in range(1000,n+1): 
18          if prime(i)*prime(i+2): 
19              a,b=i,i+2 
20              #print(i,i+2) 
21              count = count +1 
22      print('The total number of twin primes between 1000 and 1000000 is %d' %count) 
23      print('The biggest twin prime is %d %d' %(a,b)) 
