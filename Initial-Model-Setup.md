Launch the model running environment.  The key command line skills you need to run and manage models can be captured with the following commands:

    ls # list contents of current directory
    cd (directory)
    pwd # print working directory (where am I)
    aaem # the model command

Initial setup of the model initialization
    aaem setup c:\aaem\aaem\data  # windows path
    # be patient -wait a bit - doing a pre-processing

Create a copy of the initial run/config/input data into a tag example run.

    aaem copy -t example model/run_init
    # creates a model/run_example
    # see aaem help copy for details of options on copy
    # aaem copy -t (tag) 
    aaem run run_example
    # if you only want to run one (or more) community
    aaem run run_example Valdez Yakutat
    # aaem run (folder) (optional specific communities) 

Copy command lets you create copies to start playing with different scenarios.  The copy gives you a pile of the inputs and configs that you can go and twiddle different input parameters to the model to then see the effect of how changing that value changes the resulting output.
