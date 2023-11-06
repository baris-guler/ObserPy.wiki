When you first open your program there would be no stars loaded.

Program First creates an empty 'star.csv' file. then you can add stars by using
a. Add Star button at the top left corner of the program
![image](https://github.com/baris-guler/ObservaPy/assets/78046789/af901c7b-b17d-4559-a582-11ca6b0f71c2)
b. Using changing its csv file directy with excel or your ide (vs code, pycharm, etc.)

For adding stars you need to know 6 variables of the star:
a. Star Name: This is what program shows you the name of the star. It doesn't has to be real name of the star if you don't use Tess Lightcurve or simbad page feature.
b. ra(h): The stars right ascension with hour angle. ra(h) should be between 0:24. There are 3 true syntax you can enter ra value:
    1. simbad kind: "00 40 06" 
    2. hour kind: "00:40:06"
    3. float kind: "0.66833333333" (don't recommend)
c. dec(deg): The stars declination degrees. dec(deg) should be between -90:+90. There are 3 true syntax you can enter dec value:
    1. simbad kind: "+50 13 10.62" 
    2. hour kind: "+50:13:10.62"
    3. float kind: "0.21953333333" (don't recommend)
d. Epoch: time of the any minimum time without 2400000 at the start
    for example: 41220.315
e. Period: Period of the star
f. Magnitude: Magnitude of the star. It does not change anything so you can just fill it with "0" or any other number
g. Mintime start: It is an optional variable that decides how many minutes before mintime. you should start to observe the star and how many minutes after mintime. to end it (Mintime - Mintime Start). If you want it to be default leave it empty.

After creating a new .csv file or editting old star.csv file restart the program and load the .csv file by menu->load stars
![image](https://github.com/baris-guler/ObservaPy/assets/78046789/8771c94a-be02-4df4-a25b-56e84fd6f1f1)
