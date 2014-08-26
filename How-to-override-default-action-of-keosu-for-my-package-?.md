In order to do that, you have to create a new bundle and to implement listener.

# Generate a new bundle

Open a console and move to the root of your Keosu project.

Execute the following command with the name of your new gadget :
<pre><code>php app/console generate:bundle --namespace=Keosu/Gadget/[name of your package]Bundle --dir=src --format=yml --no-interaction
</code></pre>

Then you have to open the file <code>/src/Keosu/Gadget/[name of your package]Bundle/KeosuGadget[name of your package]Bundle.php</code> and add the following code in the class :
<code><pre>const PACKAGE_NAME = '[name of your package]';
</code></pre>
This is a best practice, because you can change the name of your package very easily.

# Implement a listener

First, you have to create a new folder EventListener in your bundle.
Then in this folder, you have to create a new class like : 

``` php
<?php
namespace [Your namespace]\EventListener;

use Keosu\CoreBundle\KeosuEvents;
use Keosu\CoreBundle\Event\ExportPackageEvent;
use Symfony\Component\EventDispatcher\EventSubscriberInterface;

class ExportListener implements EventSubscriberInterface
{
    /**
     * {@inheritDoc}
     */
    public static function getSubscribedEvents()
    {
        return array(
            KeosuEvents::PACKAGE_EXPORT.[your bundle classname]::PACKAGE_NAME => 'onGadgetExport',
        );
    }

    public function onGadgetExport(ExportPackageEvent $event)
    {
        // action your want to override or add
    }
}
```
In this example, we added a new action during the export of the package. The method getSubscribedEvents() return all the event listen by the listener. When the event triggered, the listener execute the method onGadgetExport() and receive a event in parameter.

All the event are located in <code>/src/keosu/CoreBundle/KeosuEvent.php</code>.

You also have to register your event in <code>Resources/config/service.yml</code>
```yaml
services:
    keosu.plugin.push.notification.exportlistener:
        class: Keosu/Gadget/[name of your package]Bundle\EventListener\ExportListener
        tags:
            - { name: kernel.event_subscriber }
```