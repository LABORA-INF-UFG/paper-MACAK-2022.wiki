   1) [my5G-core](https://github.com/my5G/my5G-core):

        ```bash 
        cd ~
        git clone --recursive https://github.com/my5G/my5G-core
        ```

   2) [non3GPP-access](https://github.com/my5G/my5G-non3GPP-access):

        ```bash 
        git clone https://github.com/my5G/my5G-non3GPP-access.git ~/my5G-core/src/ue
        cd ~/my5G-core
        go build -o bin/ue -x src/ue/ue.go
       ```