# Machine Setup V1 (Remote)

- Log into tesla/aiken.
    ```console
    foo@bar:-$ ssh e17***@tesla.ce.pdn.ac.lk
    ```
- Log into turing from it.
    ```
    e17**@turing:-$ ssh e17***@turing.ce.pdn.ac.lk
    ```
- Create a .bashrc file.
    ```
    nano .bashrc
    ```
- Replace it's content with the following.
    ```
    # !! Contents within this block are managed by 'conda init' !!
    if [ -d /storage/scratch/e17-4yp-autonomous-driving/anaconda3 ]; then
            __conda_setup="$('/storage/scratch/e17-4yp-autonomous-driving/anaconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
            if [ $? -eq 0 ]; then
                    eval "$__conda_setup"
            else
                    if [ -f "/storage/scratch/e17-4yp-autonomous-driving/anaconda3/etc/profile.d/conda.sh" ]; then
                            . "/storage/scratch/e17-4yp-autonomous-driving/anaconda3/etc/profile.d/conda.sh"
                    else
                            export PATH="/storage/scratch/e17-4yp-autonomous-driving/anaconda3/bin:$PATH"
                    fi
            fi
            unset __conda_setup
    fi
    export PATH="$PATH:/home/e17072/.local/bin"
    
    if [ -d /storage/scratch/e17-4yp-autonomous-driving/anaconda3 ]; then
            export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/storage/scratch/e17-4yp-autonomous-driving/anaconda3/lib/
            export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/storage/scratch/e17-4yp-autonomous-driving/anaconda3/envs/tf-gpu/lib
            export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/storage/scratch/e17-4yp-autonomous-driving/TensorRT-8.5.3.1/lib
    fi
    # <<< conda initialize <<<
    ```
    This script is to setup the conda environment.
- Run the following commmands to activate the conda environment.
    ```console
    e17***@turing:~$ source ~/.bashrc
    e17***@turing:~$ conda activate neat
    ```
    