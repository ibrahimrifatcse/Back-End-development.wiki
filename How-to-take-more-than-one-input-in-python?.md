```python
        def sum(a,b,c):
            return a+b+c
        
        if __name__ =='__main__':
            a, b,c  = map(int,input().split())
            print(sum(a,b,c))