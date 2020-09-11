#PANDAS
Import pandas as pd
from pandas import Series,DataFrame
Obj = series([3,6,9,12])
Obj
Out:
0   3
1    6
2    9
3   12

Obj.values
Obj.index 

To convert series to dict
a_dict=a.to_dict()

To convert dict to series 
b= series(a_dict)
 
Pd.isnull(a)

To set series name 
A.name=‘’
To set series index name
a.index.name=‘’

#DataFrame
data= pd.read_clipboard()
data
	Team	Span	Mat	Won	Lost	Tie+W	Tie+L	NR	Win %	Titles
	Chennai Super Kings	2008–2015, 2018–2019	165	100	63	0	1	1	61.28	3
	Delhi Capitals	2008–2019	177	76	97	1	1	2	44	0
	Kings XI Punjab	2008–2019	176	80	94	2	0	0	46.02	0
	Kolkata Knight Riders	2008–2019	178	92	83	0	3	0	52.52	2
	Mumbai Indians	2008–2019	187	107	78	2	0	0	57.75	4
	Rajasthan Royals	2008–2015, 2018–2019	147	73	69	2	1	1	51.37	1
	Royal Challengers Bangalore	2008–2019	181	83	92	1	1	4	47.45	0
	Sunrisers Hyderabad	2013–2019	108	57	49	1	1	0	53.70	1

data.columns

Index(['Team', 'Span', 'Mat', 'Won', 'Lost', 'Tie+W', 'Tie+L', 'NR', 'Win',
       '%', 'Titles'],
      dtype='object')


DataFrame(data,columns=['Team','Won'])
Out[10]
		Team	Won
Chennai	Super	Kings	165.0
Delhi	Capitals	2008–2019	97.0
Kings	XI	Punjab	80.0
Kolkata	Knight	Riders	92.0
Mumbai	Indians	2008–2019	78.0
Rajasthan	Royals	2008–2015,	73.0
Royal	Challengers	Bangalore	83.0
Sunrisers	Hyderabad	2013–2019	49.0
0	53.70	1	NaN


To retrieve rows
Data.head()-to get head 5 rows
Data.tail()-to get tail 5 rows

To retrieve rows using index
Data.ix[]


To assign values
data[‘’] = “”

Example:
data['Won']="0"
data
		Team	Span	Mat	Won	Lost	Tie+W	Tie+L	NR	Win	%	Titles
Chennai	Super	Kings	2008–2015,	2018–2019	0	100.0	63.0	0.0	1.00	1.00	61.28	3.0
Delhi	Capitals	2008–2019	177	76	0	1.0	1.0	2.0	44.00	0.00	NaN	NaN
Kings	XI	Punjab	2008–2019	176	0	94.0	2.0	0.0	0.00	46.02	0.00	NaN
Kolkata	Knight	Riders	2008–2019	178	0	83.0	0.0	3.0	0.00	52.52	2.00	NaN
Mumbai	Indians	2008–2019	187	107	0	2.0	0.0	0.0	57.75	4.00	NaN	NaN
Rajasthan	Royals	2008–2015,	2018–2019	147	0	69.0	2.0	1.0	1.00	51.37	1.00	NaN
Royal	Challengers	Bangalore	2008–2019	181	0	92.0	1.0	1.0	4.00	47.45	0.00	NaN
Sunrisers	Hyderabad	2013–2019	108	57	0	1.0	1.0	NaN	NaN	NaN	NaN	NaN
0	53.70	1	None	None	0	NaN	NaN	NaN	NaN	NaN	NaN	NaN

To delete column
del data[‘Team’]


#Reindexing
From numpy.random import randn

series1 =Series([1,2,3,4],index=['A','B','C','D'])
series1
Out:
A    1
B    2
C    3
D    4
dtype: int64

ser2=series1.reindex(['a','b','c','d','e'])
ser2
Out:
a   NaN
b   NaN
c   NaN
d   NaN
e   NaN
dtype: float64

ser2.reindex([‘a’,’b’,’c’,’d’,’e’],fill_value=0)
ser2
Out:
a  0
b  0
c  0
d  0
e  0
dtype: int64

Reindex method to fill index
method=‘ffill’ 


To drop a index 
ser2.drop(‘b’)
Out:
a  0
c  0
d  0
e  0

#Reading and Writing Text File
To import file 
Pd.read_csv(‘’)
Pd.read_table(‘’,sep=‘,’,header=None)

Pd.read_csv(‘’,header=none,nrows=2)

To export file
dframe.to_csv(‘.csv’)


Import sys
deframe.to_csv(sys.stdout,sep=‘,’)


#Merge
Pd.merge(dframe1,dframe2)
To merge specific column
Pd.merge(dframe1,dframe2,on=‘key’)