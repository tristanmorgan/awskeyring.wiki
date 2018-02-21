Autocomplete that can be installed with:

    $ complete -C /usr/local/bin/awskeyring awskeyring

To set your environment easily the following bash function helps:

    awsenv() { eval "$(awskeyring env $1)"; }

And if you want autocompletion for the environment function try the following:

    _awsenv_comp() {
      COMPREPLY=( $(compgen -W "$(awskeyring list)" -- "${COMP_WORDS[COMP_CWORD]}" ))
    }
    complete -F _awsenv_comp awsenv

