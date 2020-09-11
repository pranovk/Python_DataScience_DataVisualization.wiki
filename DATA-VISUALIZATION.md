# DATA VISUALIZATION


Import numpy as np
Import pandas as pd 
from numpy.random import randn
from scipy import stats
import matplotlib as mpl
import matpotlib.pyplot as plt
import seaborn as sns
%matplotlib inline

# Histrogrma
dataset1=randn(100)
plt.hist(dataset1)
 To view to datasets in one plt
plt.hist(dataset1,normed=True,color=‘red’,alpha=0.5,bins=20)

sns.jointplot(dataset1,dataset2)

sns.jointplot(dataset1,dataset2,kind=‘hex’)

# Kernal Density Estimation plot


dataset= randen(25)
sns.rugplot( dataset)
plt.ylim(0,1)


To set dataset to min
x_min=dataset.min() - 2

To set dataset to max
x_max=dataset.max() + 2

x_axis=np.linespace(x_min,x_max,100)

bandwidth=(( 4*dataset.std()**5)  / (3*len(dataset))) **0.2
￼
￼
To create a kernel for eace point and append it to the kernal_list

￼
kernal_list =[]
for  data_point in dataset:
       
        Kernel = stats.norm(data_point,bandwidth).pdf(x_axis)
kernal_list.append(kernel)

Scale for plotting 
Kernel = kernel / kernel.max()
Kernel = kernel * 0.4
Plt.plot(x_axis,kernal,color=‘red’,alpha=0.5)
Put.ylim(0,1)

To find sum of kernel 
sum_of _kde = np.sum(kernal_list,axis=0)


Kernel plot using seaborn
sns.kdeplot(dataset)

for different bandwidth
for bw in np.arange(0.5,2,0.25):
       sns.kdeplot(dataset,bw=bw,lw=1.8,lable=bw)
kernal_options =[biw,cos,epa,gau,tri,triw]

for kern in kernel_options:
   sns.kdeplot(dataset,kernal=kern,lable=kern,shade=True)


sns.kdeplot(dataset,cumulative = True)

MULTIVARIATE data plot
mean =[0,0]
cov =[[1,0],[0,100]]
dataset = np.random.multivariate_normal(mean,cov,1000)

dframe = pd.DataFrame(dataset2,columns=[‘x’,’y’])
sns.kdeplot(dframe)

sns.kdeplot(dframe.X,dframe.Y)

sns.kdeplot(dframe,bw=1)

Sns.jointplot(‘X’,’Y’,dframe,kind=‘kde’)

# Combining plot Styles

sns.distplot(dataset,bins=20)
 
To get specific plot
sns.distplot(dataset,bins=20,rug=True,hist=False)

# Box and Violin Plots
sns.boxplot([data1,data2],whis=np.inf,vert=True)


# Regression Plonts
tips =sns.load_dataset(‘tips’)
tips.head()
sns.lmplot(‘’,’’)

We can set dict to set additional arguments

sns.lmplot(‘’,’’,tips,order=4,scater_kws={‘marker’:’o’,color’:’indianred’),line_kws={‘linewidth’:1,’color’:’blue’}

set fit_reg=False in the argument if you only need scater plot

To get percentage of the data

tips[‘tips_pect’]= 100*(tips[‘tip’]/tips[‘total_bill’])

To plot 
sns.lmplot(‘’,’tips_pect’,tips)


Sns.lmplot(’’,’tips_pect’,tips,x_estimator=np.mean)

Differentiate but male and female 
sns.lmplot(’’,’tips_pect’,tips, hue =‘sex’,marker=[‘x’,’o’])

To find variation in tip on different days

sns.lmplot(’’,’tips_pect’,tips, hue =‘day’,)

sns.regplot(’’,’tips_pect’,tips)


Subplots
fig, (axis1,axis2)= pat.subplot(1,2,sharey=True)

sns.regplot(’’,’tips_pect’,tips,ax=axis1)

sns.violinplot(tips[‘’],tips[‘’],color=‘’,ax=axis2)

# heatmaps and Clustered Matrices

flight_dframe= sns.load_dataset(‘flights ’)

flight_dframe = flight_dframe.pivot(‘month’,’year’,’passengers’)

sns.heatmap(flight_dframe)
sns.heatmap(flight_dframe,annot=True,fmt=‘d’)

sns.heatmap(flight_dframe,center=flight_dframe.loc[‘january’,1955])


Subplots
f,(axis1,axis2)=sns.subplots(1,2)
Yearly_flights= flight_dframe.sum()
years=pd.Series(Yearly_flights.index.values)
years= pd.DataFrame(years)
flights=pd.Series(Yearly_flights.values)
flights = pd.DataFrame(flights)
Year_dframe = pd.concat((years,flights),axis=1)
Year_dframe.columns =[‘years’,’flights’]

sns.barplot(‘year’,y=‘flights’,data=Year_dframe,ax=axis1)
Sns.heatmap(flight_dframe,cmap=‘Blues’,ax=axis2,cbar_kws={‘orientation’:’horizontal’})

# Clustermap
sns.clustermap(flight_dframe)

To uncluster column
sns.clustermap(flight_dframe,col_cluster=False)


 To standardise by col
sns.clustermap(flight_dframe,standard_scale=1)

 To standardise by row
sns.clustermap(flight_dframe,standard_scale=0)

sns.clustermap(flight_dframe,z_score=1)

z_score subtracts mean and did by standard deviation of each col