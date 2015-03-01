# Troubleshooting FAQ

**I get "You are using JRuby which does not support fork()!" when using JRuby. What can I do about this?**

This is not really a problem. You can choose to leave RubIRCd running in the foreground, use [screen](http://www.gnu.org/software/screen/) or [tmux](http://tmux.sourceforge.net) to allow detaching/resuming of the process, or background the process via:

<pre>
nohup jruby rubircd.rb &
</pre>