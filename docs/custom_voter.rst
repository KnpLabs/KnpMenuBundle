Registering a custom menu voter
===============================

The menu matcher uses voters to decide whether a menu item is current.
If your service implements ``Knp\Menu\Matcher\Voter\VoterInterface`` and has
autoconfiguration enabled, the bundle adds the ``knp_menu.voter`` tag for you.

To run a voter before the built-in voters, give the tag a positive priority.
In this example, autoconfiguration is disabled for this service so it only
gets the explicit tag.

.. code-block:: yaml

    # config/services.yaml
    services:
        App\Menu\SectionVoter:
            autoconfigure: false
            tags:
                - { name: knp_menu.voter, priority: 100 }

Voters are called in descending order of priority. The first
``matchItem()`` call to return ``true`` or ``false`` decides the result. Return
``null`` for items your voter does not handle so the next voter can decide.

See the `KnpMenu matcher documentation`_ for more about implementing a voter.

.. _`KnpMenu matcher documentation`: https://github.com/KnpLabs/KnpMenu/blob/master/doc/05-Matcher.md
