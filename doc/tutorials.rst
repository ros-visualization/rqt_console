Tutorial
========

This tutorial drives the `turtlesim <https://docs.ros.org/en/rolling/p/turtlesim/>`_ turtle into a wall,
and uses ``rqt_console`` to find, filter and save its warnings.

.. code-block:: console

   $ sudo apt install ros-rolling-rqt-console ros-rolling-turtlesim

Open a new terminal for each command that keeps running, and source ROS 2 in each one.

1. Start turtlesim and rqt_console
----------------------------------

.. code-block:: console

   $ ros2 run turtlesim turtlesim_node

.. code-block:: console

   $ ros2 run rqt_console rqt_console

``rqt_console`` already shows the two messages that turtlesim logged at startup, a few seconds before:

.. code-block:: text

   #2  Spawning turtle [turtle1] at x=[5.544445], y=[5.544445], theta=[0.000000]   Info  turtlesim
   #1  Starting turtlesim with node name /turtlesim                                Info  turtlesim

Drag the bar under the list of messages down, to make the list taller.

2. Drive into the wall
----------------------

Send three velocity commands, one per second, to drive the turtle forward:

.. code-block:: console

   $ ros2 topic pub --times 3 -r 1 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 3.0}}"

The turtle hits the right wall, and turtlesim logs a warning at each step while it is pushed against it:

.. image:: images/console.png
   :alt: rqt_console showing the warnings of turtlesim
   :width: 700

Double click a warning: the ``Message Viewer`` shows where it comes from, ``./src/turtle.cpp:update:289``.
Close it.

3. Hide the warnings
--------------------

In ``Exclude Messages...``, click ``Warn`` in the ``...with severities`` rule.
The warnings are hidden, and the top line says ``Displaying 2 of 75 messages`` (the number of warnings changes from run to run).

Click ``Warn`` again to show them back.

4. Highlight the resets
-----------------------

Reset turtlesim, to log more messages:

.. code-block:: console

   $ ros2 service call /reset std_srvs/srv/Empty

In ``Highlight Messages...``, type ``Resetting`` in the ``...containing`` rule.
All the other messages are grayed out:

.. image:: images/highlight.png
   :alt: rqt_console with the reset message highlighted, and the other messages grayed out
   :width: 700

Click the button with a crossed-out ``A``, at the right of the rule: only the highlighted message is displayed.
Click it again, and delete the text of the rule.

5. Pause
--------

Click the pause button, at the top left: it becomes a red circle.
Reset turtlesim again: the new messages don't appear.
Click the red circle to resume: the messages logged while paused are not added later, they are lost.

6. Save, clear and load
-----------------------

Click the save button, the second one at the top left, and save the messages as ``turtle_log``: the file is ``turtle_log.csv``, the newest message first.

.. code-block:: console

   $ head -2 turtle_log.csv
   message;severity;node;stamp;location
   "Spawning turtle [turtle1] at x=[5.544445], y=[5.544445], theta=[0.000000]";"20";"turtlesim";"1796764214.138691768";"./src/turtle_frame.cpp:spawnTurtle:257"

Click the broom button, at the top right: the list is empty.

Click the load button, the first one at the top left, and open ``turtle_log.csv``: the messages are back,
but in the reverse order: ``Starting turtlesim`` is now at the top (see :ref:`Known issues`).
``rqt_console`` is now paused, so that new messages don't mix with the loaded ones: click the red circle to resume.
