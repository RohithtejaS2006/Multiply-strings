# Multiply-strings
class Solution(object):     def multiply(self,a,b):         if a=="0"or b=="0":return"0"         r=[0]*(len(a)+len(b));a,b=a[::-1],b[::-1]         for i,x in enumerate(a):             for j,y in enumerate(b):                 t=r[i+j]+int(x)*int(y);r[i+j]=t%10;r[i+j+1]+=t//10         while r[-1]==0:r.pop()         return"".join(map(str,r[::-1]))
