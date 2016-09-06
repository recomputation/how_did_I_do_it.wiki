# Building 

In order to build the software you simply need to clone it from the github.com by running the following command in the terminal:
`git clone https://github.com/recomputation/how_did_I_do_it.git`
Once that is done simply run 
`make -f Makefile`, 
which should build the utility for you.
Alongside with compiling and building the utility by default make is going to build a .sarrrc config file in the home folder of the user. 
You can generate the default one manually by running:

`touch ~/.sarrrc; printf "#Directory to store files\n/tmp/file_directory/\n#Directory to store recipies\n/tmp/recipy_directory/\n#Regexes for the files to track\n(.)*\n" > ~/.sarrrc`

In the example above the files are going to be stored in the tmp folder, so beware - files are going to disappear after the restart!

Normally, code should build no problem, but if something happens - make sure to open an issue!

![Buildphase](https://github.com/recomputation/how_did_I_do_it/blob/master/test-example/images/build.png)

# Simple example

As the use example the test cases from [gnuplot demos](http://gnuplot.sourceforge.net/demo/binary.html) were chosen due to their simplicity. There are a couple of small scripts that generate rather simple graphs. 
There are different ways to make use of the utility, but we advise to put it into the lowest level of the execution chain and build programs in out of small executable, such that the files can be rebuilt efficiently. Also, we advise to stack the utility on multiple layers and use regex to forbid the program to follow the files themselfs. Now, we will show the examples of the program running at different layers.

There is a folder called gnus with gnuplot scripts inside of it:
![GNUS](https://github.com/recomputation/how_did_I_do_it/blob/master/test-example/images/gnus.png)

Note, that simple.8.gnu is dependent on 3 other files - 1.dat, 2.dat, 3.dat;

## Lowest level
`for f in gnus/*.gnu; do ./utility.out gnuplot $f; done`
The script should produce no output, but should generate 8 files. simple.n.png, where n ranges from 1-8.
Now, if were wondering how a particular graph was generated we could simply run 
`./utility.out -f simple.1.png` to show the information that is stored in the recipe. 
![Simple 1 recipe information](https://github.com/recomputation/how_did_I_do_it/blob/master/test-example/images/test_simple1.png)

### Single dependency
Or we could run `./utility -b simple.1.png` to build an environment that is going to contains all the files needed to generate the same graph.
![Simple building environment](https://github.com/recomputation/how_did_I_do_it/blob/master/test-example/images/simple_b.png)

The script tells you the information about the location of the replicated environment. In out case it is located in the /tmp/saint-lication.OSQXYz/ . The folder structure of the output environment duplicates that of the original, but only contains the necessary files.

![Simple B Tree](https://github.com/recomputation/how_did_I_do_it/blob/master/test-example/images/simple_b_tree.png)

### Multiple Dependencies
In case of simple.1.gnu there was only a single dependency - the generation script itself and one might have thought that that is the reason why it was so simple to generate the environment, however, it is as simple as that for the multiple files as well. Lets have a look at the simple.8.gnu that is based upon 3 dat files.

Information is shown in the following picture:
![Simple 8 f flag](https://github.com/recomputation/how_did_I_do_it/blob/master/test-example/images/simple8_f.png)

Similarly to the previous example, the environment is built by using the -b flag.

![Simple 8 b flag](https://github.com/recomputation/how_did_I_do_it/blob/master/test-example/images/simple8_b.png)

The output folder structure is the following:
![Simple 8 tree](https://github.com/recomputation/how_did_I_do_it/blob/master/test-example/images/simple8_tree.png)

## Higher level
Similarly to the above, one could put the utility at the higher level:
`./utility.out ./run`
with 
`for f in gnus/*.gnu; do gnuplot $f; done` in the run.sh file

The same files are going to be produced, but now if one was to find out the information about a single picture, he would find the information how to build them in batches.
![Higher level simples](https://github.com/recomputation/how_did_I_do_it/blob/master/test-example/images/higher_simples.png)

## Using the utility at different levels

Unfortunately, due to the ptrace implementation it is impossible to make use of the ptrace interface at different levels. E.g. by using `./utility.out ./run.sh`, when run.sh is `for f in gnus/*.gnu; do ./utility.out gnuplot $f; done` .
