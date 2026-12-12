.. _exercise-reaction-duel:

Bonus exercise 6: Reaction Duel
===============================

**Goal:** turn the reaction game into a game for two players on one board.

1. Player 1 presses **SW2**, player 2 presses **SW3**. Any player presses to
   start a round.
2. After a random delay, the red LED turns on. The first player to press wins
   the round, and their LED (green or blue) lights up for one second.
3. A player who presses before the red LED gives the point to the other
   player. The first to 5 points wins the match.

.. code-block:: none

   === Reaction Duel: SW2 (player 1, green) vs SW3 (player 2, blue) ===

   Score 0 : 0. Any player presses to start the round.
   Get ready...
     Player 2 wins the round: 214.507 ms

   Score 0 : 1. Any player presses to start the round.
   Get ready...
     Player 2 pressed too early! Point for player 1.

**Concepts:** two interrupt sources, one callback for several pins, data in
messages, fairness and race conditions.

This is a bonus exercise for those who finished exercise 5. You need a second
player.

**What you work on:**

.. list-table::
   :widths: 30 70

   * - Application folder
     - ``zs-zephyr/samples/workshop/duel`` (you create it)

   * - File you edit
     - ``zs-zephyr/samples/workshop/duel/src/main.c``

   * - Build command
     - ``west build -p -b frdm_mcxa156/mcxa156 zs-zephyr/samples/workshop/duel``

   * - Flash command
     - ``west flash``

.. contents:: On this page
   :local:
   :depth: 2

.. include:: _include/before_you_start.rst

Create your application
-----------------------

Work in a copy of the reaction game, so that exercise 5 stays as it is. Run
this command in your work directory:

.. tabs::

   .. group-tab:: Linux

      .. code-block:: bash

         cp -r zs-zephyr/samples/workshop/reaction_game zs-zephyr/samples/workshop/duel

   .. group-tab:: Windows

      .. code-block:: powershell

         Copy-Item -Recurse zs-zephyr\samples\workshop\reaction_game zs-zephyr\samples\workshop\duel

The new folder contains the starter of exercise 5 in ``src/main.c``. If your
own game works, copy your version over it:

.. tabs::

   .. group-tab:: Linux

      .. code-block:: bash

         cp <path to your finished main.c> zs-zephyr/samples/workshop/duel/src/main.c

   .. group-tab:: Windows

      .. code-block:: powershell

         Copy-Item <path to your finished main.c> zs-zephyr\samples\workshop\duel\src\main.c

If your game is not finished, start from the solution of exercise 5 instead:
``zs-zephyr/samples/workshop/reaction_game/solution/src/main.c``.

Build and flash it once, before you change anything, to check that the copy
works:

.. code-block:: bash

   west build -p -b frdm_mcxa156/mcxa156 zs-zephyr/samples/workshop/duel
   west flash

Design
------

The game keeps the pattern of exercise 5: the ISR records the event and puts
it into the message queue, and ``main()`` runs the game. Three things change:

- **Two buttons, one callback.** SW3 (alias ``sw1``) gets its own
  ``struct gpio_callback``, registered with the same function. Each callback
  structure has its own pin mask, so Zephyr calls it only for its own pin. The
  ``cb`` argument tells the function which button fired:
  ``(cb == &button_cb[0]) ? 0 : 1``.
- **The message says who pressed.** ``struct button_event`` gets a second
  field, ``uint8_t player``, set to ``0`` or ``1`` by the ISR. One queue
  carries the presses of both players, in the order they happened.
- **Each player has an LED.** ``led1`` (green) for player 1, ``led2`` (blue)
  for player 2. ``led0`` (red) stays the "GO" signal.

.. admonition:: Zephyr |zephyr_version| reference
   :class: seealso

   - :zapi:`GPIO API <gpio__interface>` (``gpio_init_callback()``, ``gpio_add_callback_dt()``)
   - :zapi:`Message Queue APIs <msgq__apis>` (``k_msgq_put()``, ``k_msgq_get()``, ``k_msgq_purge()``)

Your tasks
----------

Open your copy:

.. code-block:: bash

   code zs-zephyr/samples/workshop/duel/src/main.c

Build and flash after each step, to catch mistakes early.

Step 1: the second button and the player LEDs
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Replace the single ``button`` with an array of two:

   .. code-block:: c

      static const struct gpio_dt_spec button[2] = {
              GPIO_DT_SPEC_GET(DT_ALIAS(sw0), gpios), /* SW2: player 1 */
              GPIO_DT_SPEC_GET(DT_ALIAS(sw1), gpios), /* SW3: player 2 */
      };
      static struct gpio_callback button_cb[2];

2. Add the two player LEDs, ``led1`` and ``led2``, the same way, as
   ``player_led[2]``.
3. In ``setup_gpio()``, configure the player LEDs as outputs, and configure
   **both** buttons with a loop: input, interrupt on both edges
   (``GPIO_INT_EDGE_BOTH``), ``gpio_init_callback()`` with
   ``BIT(button[p].pin)`` and ``gpio_add_callback_dt()``.

Step 2: the ISR
~~~~~~~~~~~~~~~

1. Add the field ``uint8_t player;`` to ``struct button_event``.
2. In ``button_pressed()``, find out the player from ``cb``.
3. Keep the debounce rule from exercise 5, but with one timestamp **per
   player**: ``static uint32_t last_edge_cycles[2];``. Read the pin of that
   player's button.
4. Put ``.player = p`` into the event before you send it.

Step 3: the round
~~~~~~~~~~~~~~~~~

Keep the shape of the game loop. Now each event tells you *which* player
pressed:

- **Start:** any player's press starts the round.
- **Waiting:** if ``k_msgq_get()`` returns ``0`` during the random delay, the
  player ``evt.player`` pressed too early. The point goes to the other player,
  ``1 - evt.player``.
- **React:** the first event after the red LED turns on is the winner. Print
  the player and the reaction time, and light their LED for one second.
- **Timeout:** nobody pressed. No point.

Keep a score, ``uint32_t score[2]``, and print it at the start of each round.

Step 4: the match
~~~~~~~~~~~~~~~~~

When a player reaches 5 points, print the winner of the match and set both
scores back to ``0``.

Two details that make the game fair
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- **Wait for the release.** The press that starts the round also bounces when
  the player lets go. Before the random delay starts, wait until both buttons
  read "released", wait ``DEBOUNCE_MS`` more, and call
  ``k_msgq_purge()``. Otherwise a release bounce can count as a false start.
- **Pressed just before the LED.** A press can happen a moment before the LED
  turns on, but be read from the queue just after. Then its timestamp is
  older than ``led_on_cycles``. Check the sign of the difference:

  .. code-block:: c

     if ((int32_t)(evt.cycles - led_on_cycles) < 0) {
             /* too early: point for the other player */
     }

Ideas for extensions
--------------------

- **Best of N:** set the number of points to win with a ``#define``, and print
  the fastest reaction time of the match.
- **Tie:** if the second press comes less than 1 ms after the first, call it a
  draw. Read the second event with ``K_MSEC(1)`` as timeout.
- **Handicap:** give the player who leads by 2 points an extra 50 ms delay.

Discussion
----------

- Both players press within a few microseconds. Who wins, and why is that
  fair? Look at where the timestamp is taken, and at the order of the
  messages in the queue.
- Why is one callback function enough for two buttons?
- What would go wrong if each player had their own message queue?

.. include:: _include/troubleshooting.rst
