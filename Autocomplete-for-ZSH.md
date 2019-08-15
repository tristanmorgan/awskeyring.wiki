Awskeyring implements autocompletion functions internally but with ZSH this needs to ba called with a wrapper script. Place the script in your `$fpath` and zsh will load it when starting a new shell.

    #compdef awskeyring
    
    _awskeyring() {
      export COMP_LINE="$BUFFER"
      compadd $(/usr/local/bin/awskeyring awskeyring ${words[-1]} ${words[-2]})
    }
    
    _awskeyring "$@"

P.S. if someone has a better way please tell me.