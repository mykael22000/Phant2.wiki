Phant2 is part of a suite of tools to work in Elastic with rich structured alerts.

Phant2 is a Kibana plugin that displays alerts that have been put in an elastic index.

The alerts need to follow the [Heffalump Protocol](https://github.com/mykael22000/phant1/wiki/Heffalump).

This project is seriously Alpha at the moment.

Alert list view:  
<a data-flickr-embed="true"  href="https://www.flickr.com/photos/153611151@N02/36964947260/in/dateposted-public/" title="Alert List - Sept. 9th"><img src="https://farm5.staticflickr.com/4442/36964947260_ddebd0a20c_b.jpg" width="1024" height="614" alt="Alert List - Sept. 9th"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

This is the primary operational view, showing current alerts.  It needs, amongst other things, some filters adding.

Alert Detail View: 
<a data-flickr-embed="true"  href="https://www.flickr.com/photos/153611151@N02/37190026992/in/dateposted-public/" title="Alert Detail - Sept. 9th"><img src="https://farm5.staticflickr.com/4420/37190026992_9a6884be63_b.jpg" width="1024" height="617" alt="Alert Detail - Sept. 9th"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

This gives a formatted view of the alert data, the twistie at the bottom expands to show the JSON for the alert.  Eventually this will be more of a debug tool than an operational interface, as the, as yet unwritten, Alert Info view, which will be template based, will be used instead.
