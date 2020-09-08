Welcome to the Python_DataScience_DataVisualization wiki!

# Notes:
Pip3 install notebook
Pip jupyter notebook

# CREATING ARRAYS:
Import numpy  as np

List =[1,2,3]
Array1= np.array(list)
array1
array([1,2,3,4,])
List2= [5,6,7,8]
MATRIXview:
lists=[list1,list2]
Array2= np.array(lists)
Array2
To view shape:
array2.shape
To view data type
Array2.dtype
Np.zeros(5)
zero_array = np.zeros(5)
zeros_array.dtype 

N.empty(5)
Np.eye(5)
Np.ones(5,5)
Np.arange(5)


# INDEXING ARRAYS:
arr=np.arrange(0,11)
arr
Output:
array([0,1,2,3,4,5,6,7,8,9,10])
arr[8]
Output: 8

arr[1:5]
Out:
array([0,1,2,3,4,5])
arr[1:5]=100
Arr
Out:
array([100,100,100,100,100,100,6,7,8,9,10])
slice_of_arr=arr[0:6]
slice_of_arr
Out:
array([0,1,2,3,4,5])
slice_of_arr[:]=99
slice_of_arr
Out:
array([99,99,99,99,99,99])
arr_copy=arr.cpy()
arr_copy
Out:
Out:
array([99,99,99,99,99,99,6,7,8,9,10])

ARRAY TRANSPOSITON:
arr=np.arrange(50).reshape(10,5)
Arr.T
Np.dot(arr.T,arr)

arr=np.arrange(50).reshape(5,5,2)
Arr.transpose(1,0,2)
Arr.swapaxes(0,1)

UNIVERSAL ARRAY FUNTIONS:
To take square root
Np.sqrt(arr)
EXPONENTIAL
Np.exp(arr)
a=Np.random.randn(10)
a
Np.add(a,b)
np.maximum(a,b)

ARRAY PROCESSING:

Import matplotlib.pyplot as plt
%matplotlib inline
Points = np.arrange(-5,5,0.01)
Dx,dy=np.meshgrid(points,points)
z=(np.sin(dx) + np.sin(dy))
z
Plt.imshow(z)
Put.colorbar()
Put.title((‘plot z’))
a=np.array([1,2,3,4])
b= np.array([100,200,300,400])
condition= np.array([true,true,false,false])
Ans=[(a_val if cold else b_val)] for a_val,b_val,cond in zip(a,b,conditon)]
ans
(or) ans.where(condition,a,b)

From bumpy.random import randn

Arr= randn(5,5)
arr
Np.where(arr<0,0(if true),arr(if false))



Arr.sum(0)
Arr.mean()
Arr.std()
Arr.var()


bool_array=np.array([true,false,truse])
bool_array.any() #returen anything in the array is true
bool_array.all()#returen anything in the array is false

#sort
arr= randn(5)
arr

Arr.sort()# arangs in assending
 Np.unique(arr)# returns unique values in the array
# test values in one array
arr= np.array([‘france’, ‘usa’])
Np.in1d([‘france’, ‘usa’,’sweden’],arr)
Out:
array([true,true,false])


ARRAY INPUT AND OUTPUT:
arr=np.arange(5)
Np.save(‘myarray’,arr)
Np.load(‘Murray.npy’)

#to save multiple arrays
Np.savez(‘ziparray.npz’,x=arr1,y=arr2)
archive_array=np.load(‘zip array.npz)
archive_array[‘x’]
Out:
arr1

#to save as text file 
Np.savetxt(‘mytextarray.txt’,arr,delimiter=‘,’)
#to load
np.loadtxt(‘mytextarray.txt’,arr,delimiter=‘,’)
