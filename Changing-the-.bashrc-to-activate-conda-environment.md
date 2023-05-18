The following guidelines need to be followed to **train and run the TCP code in turing server**.
- Log into turing server. 
- Replace the content inside .bashrc with the following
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
- Run the following commmands to activate the conda environment.
    ```console
    e17***@turing:~$ source ~/.bashrc
    e17***@turing:~$ conda activate neat
    ```
    