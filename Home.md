        dialyzer --plt $(DIALYZER_PLT) $(DIALYZER_ARGS) --src $(DIALYZER_SRC) $$(ls -1d lib/*/ebin deps/*/ebin | sed -e 's@^@-pa @') |&  tee dialyzer_output.txt > /dev/null
        priv/filter_dialyzer.sh || exit 0 # let Jenkins decide the build's status

