Registering a custom menu voter
===============================

The menu matcher uses voters to decide whether a menu item is current.
If you set the item's current state explicitly with ``setCurrent(true)`` or
``setCurrent(false)``, the matcher skips the voters for that item.

For example, this voter compares the item's ``section`` extra with the
``section`` attribute of the current request. It returns ``null`` for items
without a section so that the next voter can decide.

.. code-block:: php

    namespace App\Menu;

    use Knp\Menu\ItemInterface;
    use Knp\Menu\Matcher\Voter\VoterInterface;
    use Symfony\Component\HttpFoundation\RequestStack;

    final class SectionVoter implements VoterInterface
    {
        public function __construct(private RequestStack $requests)
        {
        }

        public function matchItem(ItemInterface $item): ?bool
        {
            $section = $item->getExtra('section');
            if (null === $section) {
                return null;
            }

            return $section === $this->requests->getCurrentRequest()?->attributes->get('section');
        }
    }

With autoconfiguration enabled, the bundle adds the ``knp_menu.voter`` tag
to services that implement ``VoterInterface``. Voters run in descending
order of priority. The first ``true`` or ``false`` result wins. A positive
priority runs before the built-in voters and a negative one runs after them.

To set the priority on an autoconfigured service, add
``#[AsTaggedItem(priority: 100)]`` above the class and import
``Symfony\Component\DependencyInjection\Attribute\AsTaggedItem``.
Alternatively, you can set the priority on the tag in your service configuration.

.. code-block:: yaml

    # config/services.yaml
    services:
        App\Menu\SectionVoter:
            arguments: ['@request_stack']
            tags:
                - { name: knp_menu.voter, priority: 100 }

See the `KnpMenu matcher documentation`_ for more about implementing a voter.

.. _`KnpMenu matcher documentation`: https://github.com/KnpLabs/KnpMenu/blob/master/doc/05-Matcher.md
