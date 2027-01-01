# The MacPorts port of the Automatio command line tool

`net/automatio/Portfile` builds [`automatio`](https://github.com/automatio-co/cli), the command line tool of [Automatio](https://automatio.ai), from source with [MacPorts](https://www.macports.org). You describe a job in plain words, a language model at automatio.ai works on it and the answer comes back in your terminal.

The port is checked here on a Mac with Apple silicon and on one with an Intel processor: `port lint --nitpick`, `port -vst install`, `port test`, then the installed program, its man page and its shell completions.

## Use it before it is in the MacPorts tree

```sh
git clone https://github.com/automatio-co/automatio-macports.git /opt/automatio-ports
cd /opt/automatio-ports && portindex
# put this line above the rsync line in /opt/local/etc/macports/sources.conf:
#   file:///opt/automatio-ports [nosync]
sudo port install automatio
```

Then make an API key at [automatio.ai/integrations](https://automatio.ai/integrations?tab=api-keys), run `automatio login` and ask:

```sh
automatio run "In one sentence: what is the newest stable Go version?"
```

An account is free to start with 1,000 credits, no card. Answers come from a language model and can be wrong.

This port was written with the help of an AI coding tool (Claude Code). MIT license. Help: support@automatio.ai
