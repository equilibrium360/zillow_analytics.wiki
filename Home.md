Welcome to the zillow_analytics wiki!

Following is the link for the dataset we are working
https://www.kaggle.com/c/zillow-prize-1/kernels

**Description of Dataset:**  

Properties_2017.csv is a 2,985,217 row dataset of residential properties in 3 California Counties:

Los Angeles   (FIPS = '06037')       2,012,741 properties
Orange        (FIPS = '06059')         745,800 properties
Ventura       (FIPS = '06111')         223,744 properties

No documentation exists as to the completeness of this data with regard to Zillow's residential property inventory in these counties nor for the total number of assessed properties recognized by the counties.

column [0], parcelid is primary key (unique)

Please add set of rules we want to follow
1) Camel case
2) DF indicates dataframe

State's plots are using:
plt.figure(figsize = (25,12))
zw2color = (['#5477bb','#87bc43']) #zillow branding color pallette
