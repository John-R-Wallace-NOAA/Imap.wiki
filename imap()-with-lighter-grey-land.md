
imap() with lighter grey land than the default. rgb(225/255, 225/255, 225/255) is not a named grey color in R.


    imap(longrange= c(-145, -115) , latrange = c(30, 49), poly = c(rgb(225/255, 225/255, 225/255), "blue", 
        "forestgreen", "dodgerblue", NA), grid = TRUE, axes = 'latOnly', bg = "white", zoom= FALSE, 
        grid.col = col.alpha('grey', alpha = 0.50))
 
 

Without the lakes, but still with state boundaries would be:
          
    imap(longrange= c(-145, -115) , latrange = c(30, 49), longlat = list(world.h.land, world.h.borders), 
         col = c("black", "cyan"), poly = c(rgb(225/255, 225/255, 225/255), NA), grid = TRUE, 
         axes = 'latOnly', bg = "white", zoom= FALSE, grid.col = col.alpha('grey', alpha = 0.50))       
 
 
 