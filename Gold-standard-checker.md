I wrote a litte checking tool that enables you to see for each of the html gold standard link files that Meg sends around each week which of the entries you have done already. 
**Caveat: Data dumps only appear only on Sundays, so you can't check on things that happened after Sunday before the next Sunday.**

Here are the steps how to use it:

1. Exeute the standard data reduction pipeline as instructed [here](Standard reduction pipeline). This will create the HDF5 database files in the same folder where you have saved the CSV database dump file. **Note: This step will create currently approx. 5 GB of data.**
2. Go to the `P4_sandbox/planet4` folder.
3. Locate the program `gold_standard_checker.py`. When launching it with option `-h` you get some (hopefully) helpful text, but in summary, it has 
    * one required (i.e. 'positional') argument which is the path to the HTML file you want to check your status for,
    * two optional arguments, but for users other than me they become required, unless you store your data in exactly the same paths as me, (which is unlikely), and you want to check for yourself and not me (likely).
     1. `--user` controls with username to check for. A list is given with the exact spelling you have to choose from
     2. `--datadir` is the path to the directory where you stored the CSV datafile.

For example, the command could look like this for Meg:
```bash
python gold_standard_checker.py html_file_path --username mschwamb --datadir path_to_folder_with_csv
```

If you find any bugs, don't hesitated to report them with the `Issues` link on the right.