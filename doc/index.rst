rqt_console
===========

``rqt_console`` shows the log messages of all the ROS 2 nodes, and filters them.
Every message that a node logs, like ``RCLCPP_INFO()`` in C++ or ``get_logger().info()`` in Python,
is also published on the ``/rosout`` topic (``rcl_interfaces/msg/Log``): ``rqt_console`` lists them.
It is an `rqt <https://docs.ros.org/en/rolling/p/rqt/>`_ plugin: it runs in its own window, or inside ``rqt`` next to other plugins.

.. code-block:: console

   $ sudo apt install ros-rolling-rqt-console
   $ ros2 run rqt_console rqt_console

.. image:: images/console.png
   :alt: rqt_console showing the warnings of turtlesim
   :width: 700

Follow :doc:`tutorials` to find the warnings of turtlesim step by step.

.. toctree::
   :maxdepth: 2

   self
   tutorials
   Package information </standards>

1. Running it
-------------

* ``ros2 run rqt_console rqt_console`` opens ``rqt_console`` in its own window.
* ``rqt -s rqt_console`` does the same, from ``rqt``.
* ``rqt`` opens ``rqt``: add ``rqt_console`` from ``Plugins > Logging > Console``.

At startup, ``rqt_console`` also gets the messages that were published just before:
the nodes keep their messages on ``/rosout`` for 10 seconds, and ``rqt_console`` gets the last 10 of each node.

2. The messages
---------------

Each message is a row, the newest at the top:

* ``#``: the number of the message, in the order it arrived.
* ``Message``: the text. Its icon shows the severity.
* ``Severity``: ``Debug``, ``Info``, ``Warn``, ``Error`` or ``Fatal``.
* ``Node``: the name of the logger, usually the name of the node.
* ``Stamp``: the time the message was logged.
* ``Location``: the file, function and line of the code that logged it.

The line at the top says how many messages are displayed: ``Displaying 2 of 75 messages`` when filters hide some of them.

* Click the header of a column to sort by it. Click ``#`` to go back to the newest first.
* Right click a header to hide its column, or to show all the columns again.
* ``Fit Columns`` resizes the columns to their content.
* Double click a message to open it in a ``Message Viewer`` window, with all its fields.
* Select messages and press ``Delete`` to remove them. Without a selection, ``Delete`` asks to remove all the messages.

Right click a message for more actions:

* ``Copy Selected`` copies the selected messages as text, like the ``Message Viewer`` shows them.
* ``Browse Selected`` opens the selected messages in a ``Message Viewer``.
* ``Exclude`` and ``Highlight`` should add a filter for the severity, the node or the text of the selected messages:
  today they fail (see :ref:`Known issues`). Add the filters with the ``+`` buttons instead.

3. Filtering
------------

The bottom of the window has two lists of rules:

* ``Exclude Messages...``: the messages that match any of these rules are hidden.
* ``Highlight Messages...``: the messages that don't match any of these rules are grayed out.
  The button with a crossed-out ``A`` hides them instead.

The ``+`` button next to each list adds a rule:

* ``...containing``: the text of the message contains this text.
* ``...with severities``: the severity is one of the selected ones. Click a severity to select it, and click it again to unselect it.
* ``...from node``: the node is one of the selected ones. The list has the nodes of the messages received so far.
* ``...from time range``: the stamp is between the start and end time. Uncheck the end time to match all the messages after the start time.
  A new rule starts and ends at the current time: it matches nothing until the times are changed.
* ``...from location``: the location contains this text.
* ``Custom``: a text, severities and nodes together: a message must match all of the ones that are set.

``...with severities``, ``...from node``, ``...from time range`` and ``Custom`` can only be added once to each list.

A new ``rqt_console`` starts with an empty ``...with severities`` rule to exclude, and an empty ``...containing`` rule to highlight.

Each rule has:

* a check box, to turn it off without deleting it;
* a ``-`` button, to delete it.

The text of ``...containing`` and ``...from location`` is case sensitive.
With ``Regex``, it is a regular expression that must match the whole text, with an implicit ``.*`` at the start, unless it starts with ``^``,
and at the end, unless it ends with ``$``: ``^Reset`` matches ``Resetting turtlesim.``.
The rule is applied half a second after the text stops changing.

4. Pausing, clearing, saving and loading
----------------------------------------

The buttons at the top left:

* Load: reads messages from a file saved by ``rqt_console``. After loading, ``rqt_console`` is paused, so the loaded messages stay alone.
* Save: writes the displayed messages, the ones that the filters don't hide, to a ``.csv`` file, the newest first.
* Pause: stops adding new messages. The messages that arrive while paused are lost, not kept for later.
  The button becomes a red circle: click it to resume.

The broom button at the top right clears all the messages, and restarts the numbering at 1.

A saved file has one line per message, with ``;`` between the fields:

.. code-block:: text

   message;severity;node;stamp;location
   "Spawning turtle [turtle1] at x=[5.544445], y=[5.544445], theta=[0.000000]";"20";"turtlesim";"1796764214.138691768";"./src/turtle_frame.cpp:spawnTurtle:257"

The severities are numbers: 10 for ``Debug``, 20 for ``Info``, 30 for ``Warn``, 40 for ``Error`` and 50 for ``Fatal``.

5. Settings
-----------

The gear icon in the title bar opens the settings:

* ``Rosout Topic``: the topic to listen to. It lists all the topics of type ``rcl_interfaces/msg/Log``. ``/rosout`` by default.
  ``rqt_console`` subscribes with the transient local durability: it only receives the publishers that are transient local too, like ``/rosout``.
* ``Buffer Size``: the maximum number of messages, 20000 by default. Beyond it, the oldest messages are removed.
* ``Show ANSII Colors``: shows the ANSI color codes of the messages as colors, instead of as text.
  The list changes when it is redrawn, for example after clicking a message.

When ``rqt_console`` closes, it saves the filters, the buffer size, the colors, the size of the parts of the window, and if it was paused.
They are restored the next time. A ``rqt_console`` closed while paused, for example after loading a file, starts paused, and shows no messages until it is resumed.
The topic is not saved: ``rqt_console`` always starts on ``/rosout``.

.. _Known issues:

6. Known issues
---------------

* The ``Exclude`` and ``Highlight`` actions of the right click menu do nothing,
  and print ``AttributeError: 'QAction' object has no attribute 'parentWidget'`` in the terminal.
* Adding a ``...from time range`` rule while messages are selected fails, with
  ``AttributeError: 'Message' object has no attribute 'time_as_datestamp'``: the rule is not added.
  Unselect the messages first: ``Ctrl`` + click a selected message unselects it.
* After changing the topic in the settings, the settings show ``/rosout`` again, and choosing ``/rosout`` has no effect: ``rqt_console`` stays on the other topic.
  Restart ``rqt_console`` to go back to ``/rosout``.
* Loading a saved file reverses the order of the messages: the file has the newest message first, and it gets the lowest number.
