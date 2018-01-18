What is machine learning:   A computer or program a machine is said to learn from experience E for a task T if the performance of the machine for the task increases wit experience E

example:  the playing of checker :  here  E: experience of playing many checker games  T:Playing of checker game  P: Probability of wining the game by the program

Any machine learning problem can be of 2 types:  1. Supervised   2. Unsupervised    
Supervised: We know the input and what the output should be like. There is a relation between input and output Its again of 2 type:   1. Regression: we predict the result with continous output. ex: the determination of price of a house  can be predicted by the size of houses.  classifcation: we predict the result depending on descrete output. eg:  the house will be sold or not depending on a cut off price. If it is mor than cut off price, it will not be sold, if less then cut off price, it will be sold

2. UnSupervised learning: a cluster of data is given and we do not know how the output should look like.  

clustering: Take a collection 1000000 genes and find a way to automaticaly group these genes into groups that are somehow related to some other variables like lifespan, location etc.  

non -clustering : the cocktail party where we need to distinguish between voice and music


Linear Regression:   
(x,y): training set
(x(i),y(i)) is called a training example  
m= no of training sets  
x= input variable/feature  
y= target variable/output  

A linear regression line has an equation of the form Y = a + bX, where X is the explanatory variable and Y is the dependent variable. The slope of the line is b, and a is the intercept (the value of y when x = 0).  
h-hypothesis which maps x to y  
hθ(x) = θ0 + θ1(x)  
shorthand: h(x) 

**Cost Function:  **

We can measure the accuracy of our hypothesis function by using a cost function. This takes an average difference  
 (actually a fancier version of an average) of all the results of the hypothesis with inputs from x's and the actual  
 output y's.  

J(θ0,θ1)=12m∑i=1m(y^i−yi)2=12m∑i=1m(hθ(xi)−yi)2
