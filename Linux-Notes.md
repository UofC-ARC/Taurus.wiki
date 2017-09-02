Most of our work usually involves dealing with multiple terminal windows. The programs and shortcuts below may prove to be useful.

###  Tmux - Multiple terminals in one window by dividing the window
Navigating in Tmux
* Ctrl + B + % = Vertical divide
* Ctrl + B + “” = Horizontal divide
* Ctrl + B + ? = help
* Ctrl + B + arrow keys = move around
* Ctrl + B then Ctrl + Arrow key = adjust screen size
* Ctril + B + PgUp = Enable scroll up/down, press Q to disable

###  Screen - Multiple terminals in one window by switching between them
Navigating in Screen
* Screen = creats new screen
* Ctrl + A, ? = help
* Ctrl + A, N/P = navigating within a screen

* Closing terminal does not kill screen, if we want to kill all,, detach then run kill command
* screen -list
* screen -dr
* killall screen

### Source catkin workspace - This is done often enough to make special note of
source ~/catkin_ws/devel/setup.bash