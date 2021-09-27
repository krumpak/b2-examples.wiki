```
Start status check ...
<?php
  $username   = "udelezenecXX";
  $password   = "XXXXXXXX";

  // Connection
  try {
    $conn = new PDO( "mysql:host=localhost;dbname=$username", $username, $password );
    // set the PDO error mode to exception
    $conn->setAttribute( PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION );
    echo "Connected successfully";
  } catch ( PDOException $e ) {
    echo "Connection failed: " . $e->getMessage();
  }
  $conn = null;
?>
```