This page details the Python implementation for the Basic Fusion workflow. The master script for the workflow is basicFusion/util/TerraGen/BFprocess.py. In order to run this script, run the basicFusion/util/configureEnv.sh script and then activate the Basic Fusion Python virtualenv:

```source activateBF```

Run `python BFprocess.py -h` to see the arguments. This script performs the following steps:

1. Pull the tarred input from Nearline. Verify integrity of the tar file, then untar the data.
2. Run the Basic Fusion program on each orbit of the untarred input data.
3. Push the Basic Fusion output data back to Nearline.

PBS scripts use #PBS -l flags=commtransparent. Need to ask NCSA to add user to list that allows use of this flag. This flag spreads the nodes across the entire system. Needed because each MPI rank has high IO output and jobs were causing network congestion.
