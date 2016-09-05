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

As the use example the test cases from [gnuplot demos](http://gnuplot.sourceforge.net/demo/binary.html) were chosen.



