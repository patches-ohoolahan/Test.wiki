Content
[Possible easy solutions to Multicollinearity](https://github.com/blackwoodseven/modeling/wiki/7-Multicollinearity#Possible easy solutions to Multicollinearity)
Multicollinearity and hierachy effects
Possible easy solutions to Multicollinearity
Can the problem be solved by splitting a variable into two or more? E.g. splitting Magazines into Fagblade, Magazines etc..
Can parameters be tweaked to fix the problem? E.g. adjust carry-over and saturation.
Can variables be added up, into one variable? E.g. Dailies and Regional.
It is possible to obmit one variable? E.g. ”Direct” or SEO.
Multicollinearity and hierachy effects
Multicollinearity
The following describes one way of dealing with multicollinearity (MC), partly guided by some expected hierachy effects between online and offline media channels.
The model looks as follows

where vif tells us that it suffers from severe MC. The following table shows the magnitude of the lm coefficients with and without the Online and Media variables.
|Included|Online coeff.|Media coeff.| |:--|:--|:--| |both|901|67| |Online only|1037|| |Media only||374|
Including both variables shows that Online is approx. 13.4 times more efficient than Media, which seems incorrect based on common business sense. Removing Media, the effect of Online only increased 1037/901 ~ 1.15, while removing Online increases the effect of Media by 374/67 ~ 5.6.
The fact that the effect of Media increases much more than the effect of Online, suggests that Online is too large compared to Media and that the true coefficient of Media should probably be between 67 and 374.
The solution to MC is always to create a new composite variable where the relative weight of the variables is determined by the analyst. Hence we introduce a new variable and the model becomes

A starting point for setting the value of kappa could 901/374 ~ 2.4. In this particular case we ended up with a value of 3 corresponding to a Media coefficient of 300.
Hierachy effects
Even though the procedure described above drastically decreased the effect of Online, we still believe that the effect of Media is underestimated. This stems from a hierachy effect we know exists in marketing, namely that offline ads can drive the sale in the online channels, offline ads -> online sale.
Without correcting our linear regression model fitting coefficients for this effect, business KPIs calculated for offline will be underestimated and online will be overestimated. What follows now is a poor mans/dirty hack approach to correcting our linear fit for the hierarchical effects that it does not include.
The basic idea is to model online orders using the Media variable, probably with all new adstock parameters, and use this to move offline orders from online and back to offline. The new model becomes

where the only regressor/explaining variable is Media, i.e. offline channels, and the residual we take as the number of orders we can actually contribute to the online channels. Note you may be need to include additional variable, e.g. a trend variable, as otherwise Media might do a pretty bad job, see this example.

Lets define the total number of orders from Media and Online from the original model, and the new Media contribution to Online (the sum(...) is what you would do in R :)

We can now define correctional factors for Media and Online that are supposed to adjust your MediaElasticity and/or MediaWeight in your mediaParameter object of the original model. The factors are defined as

Mind that this IS a dirty hack, hopefully we will soon have a true hierarchical model.