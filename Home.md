# Introduction
This is the wiki for the Beertime app, which can be found on [this page](http://beertime.poulrosenberg.dk/) (or [this page](https://pouls-beertime.herokuapp.com/) if missing SSL certificate bothers you).

The purpose of this wiki is to show you how many assumptions there has been made, and how big of a simplification this is to the real world, such that you wont sue me for it not being totally accurate. The purpose of the app, is NOT to misdirect its users (with alcohol addictions) to prepare there beers, however, it serves as a fun little guestimate.

# The Container Types
All of the containers are assumed to be cylindrical, and their sizes and masses are varying, assuming. I have picked the different types as they seem to be the most popular containers for beer (except my favorite one: the draft beer), which are two cans and two bottles.

What about the exact dimensions of the containers? - They will be listed below:

### Small can (0.25 L)
_Dimensions and image comes from [this page](https://www.webpackaging.com/en/portals/ballcorporation/assets/12474077/250ml-standard/)._
* Width: 0.0663 m
* Height: 0.092 m
* Mass: 0.25 kg

![Small can](https://www.webpackaging.com/Up/Comp/39/11059479/12474077-ZWNJTCGL/i/main/Ball%20250.jpg)



### Medium can (0.33 L)
_Dimensions and image comes from [this page](https://www.webpackaging.com/en/portals/ballcorporation/assets/11059496/330ml-standard/)._
* Width: 0.0663 m
* Height: 0.1152 m
* Mass: 0.33 kg

![Medium Can](https://www.webpackaging.com/Up/Comp/39/11059479/11059496-IGEFGFJU/i/main/Ball%20330.jpg)





### Small bottle (0.33 L)
_Dimensions and image comes from [this page](https://www.univerre.ch/en/product/beer-bottle-crown-33cl-long-neck-black/)._

The bottle is assume to be a cylinder with uniform width, which can be seen on the picture below is NOT the reality, and is thus a major simplification. The thickness of the bottle is calculated using the (internal) volume of the bottle, and the height, which kind of averages the width of the bottle, and is calculated by using the formula for a cylinder's volume:

![equation](https://latex.codecogs.com/png.image?\dpi{110}%20V%20=%20\pi%20h%20r^2%20\implies%20r%20=%20\sqrt{\frac{V}{\pi%20h}})

Thus

![equation](https://latex.codecogs.com/png.image?\dpi{110}%20w%20=%202r%20\implies%20w%20=%202\sqrt{\frac{V}{\pi%20h}})

And with the volume of 0.33 L (or 0.00033 cubic metres) and a height of 226.5 mm, I use:
* Width: 0.0431 m
* Height: 0.2265 m
* Mass: 0.33 kg

![Small bottle](https://www.univerre.ch/wp-content/uploads/2021/10/beer-bottle-crown-33cl-long-neck-black.jpg)




### Large bottle (0.75 L)
_Dimensions and image comes from [this page](https://www.univerre.ch/en/product/belgian-style-beer-bottle-crown-75-cl-oak-light/)._

Yes. For the large bottle, I use the dimensions from the Belgian style beer bottle - I AM a man of class.

The width of the large bottle is achieved by using the same general method that was used in for the small bottle. Thus, by containing our beer in a 
300.0 mm tall 0.75 liter container, we get:

* Width 0.0564 m
* Height: 0.300 m
* Mass: 0.75 kg

![Large bottle](https://www.univerre.ch/wp-content/uploads/2019/10/belgian-style-beer-bottle-crown-75-cl-oak-light-1.jpg)







# The Simulation
Of course this (like EVERYTHING else in the universe) is has its foundation in physics ♡ 


## The Physics
### Newton's Law of Cooling
Newton was the boss. Even though he died a virgin, he was the boss. There is a mathematical formulation of Newton's cooling law on [its Wikipedia page](https://en.wikipedia.org/wiki/Newton%27s_law_of_cooling). To sum it up in words, it basically says that the rate of cooling (i.e. temperature change) is proportional to the change of temperature between the given body and its surroundings. Say, we consider the temperature of our beer as a function of time  ![T(t)](https://latex.codecogs.com/png.image?\dpi{110}%20T(t)), which is in some environment temperature ![T_env](https://latex.codecogs.com/png.image?\dpi{110}%20T_{env}), then the (heat) energy will will change depending on the beers surface area A and the heat transfer coefficient of the beer k as:

![equation](https://latex.codecogs.com/png.image?\dpi{110}%20\frac{dQ}{dt}%20=%20-kA(T(t)-T_{env}))

The change of heat energy can then be converted to the rate of temperature by using the heat capacity of beer (assumed to be around C = 4200 J/kgK as it is for water), and the mass m is dependent on the type of container the beer is in. I remember this formula from kindergarten:


![heat cap eq](https://latex.codecogs.com/png.image?\dpi{110}%20dQ%20=%20mCdt%20=%20mC(t_{i+1}-t_{i})%20\implies%20t_{i+1}%20=%20\left(%20\frac{1}{mC}%20\right)(dQ%20+%20mCt_i)%20=%20\dfrac{dQ}{mC}%20+%20t_i)



This is thus a differential equation, and we will therefore expect (spoiler alert) the temperature to follow an exponential-like function through time. However, this app solves the problem through simulation, where it iterates through time, where each time increment calculates the heat transfer and the temperature change of the beer. It terminates when the beers temperature is within 0.1 degrees of the target temperature, thus having a beer reaching the same temperature as its surrounding's an achievable goal.






 