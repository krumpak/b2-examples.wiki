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
    echo "<b style='color:green'>Connected successfully</b>";
  } catch ( PDOException $e ) {
    echo "<b style='color:green'>Connection failed: " . $e->getMessage() . "</b>";
  }
  $conn = null;
?>
```