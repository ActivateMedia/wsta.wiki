# Back-end Template Override

* /home/wsta/public_html/administrator/templates/wsta_backend/html/com_media/html/medialist/details_doc.php

Line 28 added:

```<input width="220" value="<?php echo JURI::root().'images/'.$this->_tmp_doc->path_relative; ?>" onclick="this.select()" />```

# Writable folders
chmod -R ug+w administrator/cache cache logs images tmp
