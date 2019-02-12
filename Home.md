# PackmanGame  ![200px-pac_man svg](https://user-images.githubusercontent.com/44754325/49365224-e9cd5f00-f6ee-11e8-8a7b-4521bce0280f.png)
## Automatic game system design
### classDiagram
![copy of software component diagram 1](https://user-images.githubusercontent.com/44754325/51087561-9f171c00-175d-11e9-9207-92acacb3e03f.png)
### Detailed information about class's:
#### runAuto class
- First, there will be a constructor who will receive the address that the game will run, and the builder will receive the number of times he must run.
- The server will then start and receive the address of the game.
- And start running on each game in conjunction with the algorithm we built.
Detailed information about the algorithm is found in README (Algorithems package)
- After which the server is closed and then again (repeated as many times as the initial constructor)
- The program will then refer to dataBase with the id of the map we are working on.
Make an average and compare results
### Server Results vs. Player Manual
``` 
            Data		                         Game Manual                    Game automatic	    Comparison
 Serial:     ID:	        Map ID:	           Long Time:	      points:	   Long Time:	       points:	
   1	  315660712     Ex4_OOP_example1.csv	08/01/2019 17:00	54.0       08/01/2019 17:04	51.0 	Manual
   2	  315660712	Ex4_OOP_example2.csv	08/01/2019 17:06	72.0	13/01/2019 17:09	71.6	Manual
   3	  315660712     Ex4_OOP_example3.csv	08/01/2019 17:11	63.8	13/01/2019 17:15	61.2	Manual
   4	  315660712     Ex4_OOP_example4.csv	08/01/2019 17:16	74.0	13/01/2019 17:19	81.2	Manual
   5	  315660712     Ex4_OOP_example5.csv	08/01/2019 17:22	74.5	13/01/2019 17:27	81.2	Manual
   6	  315660712     Ex4_OOP_example6.csv	08/01/2019 17:31	11.0	13/01/2019 17:34	14.0	Manual
   7	  315660712     Ex4_OOP_example7.csv	08/01/2019 17:39	70.2	13/01/2019 17:44	68.4	Manual
   8	  315660712     Ex4_OOP_example8.csv	08/01/2019 17:46	61.8	13/01/2019 17:50	31.1	Manual
   9	  315660712     Ex4_OOP_example9.csv	08/01/2019 17:57	54.6	13/01/2019 18:05	40.3	Manual
```

 #### ClassDiagram
![software component diagram](https://user-images.githubusercontent.com/44754325/50836257-71973080-1361-11e9-843d-9ed415a7d98b.png)