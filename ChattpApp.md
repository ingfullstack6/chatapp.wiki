TCPClient webClient;
TCPServer webServer = TCPServer(80);
char myIpAddress[24];

// Chat history
String chatHistory = "Welkom to the magicPhoton app";


void setup() {
    
    Particle.variable("chatHistory", chatHistory);
    
    Particle.variable("ipAddress", myIpAddress, STRING);
    IPAddress myIp = WiFi.localIP();
    sprintf(myIpAddress, "%d.%d.%d.%d", myIp[0], myIp[1], myIp[2], myIp[3]);

    webServer.begin();
    Particle.function("postMessage", postChatMessage);

}

int postChatMessage(String message) {

    // Add message to chatHistory
    chatHistory =  String(chatHistory + ",");  // concatenating two strings
    chatHistory =  String(chatHistory + message);

    if (message == "hallo") {
        chatHistory =  String(chatHistory + ",");  // concatenating two strings
        chatHistory =  String(chatHistory + "Hallo meneer!");
    }

    if (message == "Hey") {
        chatHistory =  String(chatHistory + ",");  // concatenating two strings
        chatHistory =  String(chatHistory + "Hey mooie man!");
    }
    
    if (message == "moghe") {
        chatHistory =  String(chatHistory + ",");  // concatenating two strings
        chatHistory =  String(chatHistory + "Goejemoggel!");
    }

    if (message == "hoe gaat het ?") {
        chatHistory =  String(chatHistory + ",");  // concatenating two strings
        chatHistory =  String(chatHistory + "Met mij goed hoe gaat het met jou?");
    }

    if (message == "goed lekker aan het programmeren") {
        chatHistory =  String(chatHistory + ",");  // concatenating two strings
        chatHistory =  String(chatHistory + "Topper!");
    }

    return 1;
}

void loop() {
    if (webClient.connected() && webClient.available()) {
        serveWebpage();
    }
    else {
        webClient = webServer.available();
    }
}

void serveWebpage() {
    //TODO: read in the request to see what page they want:
    //TODO: retrieve larger content from flash?

webClient.println("<html>                                                                                                                                                                   ");
webClient.println("    <head>                                                                                                                                                               ");
webClient.println("        <script src=\"//ajax.googleapis.com/ajax/libs/angularjs/1.5.3/angular.min.js\"></script>                                                                          ");
webClient.println("        <script src=\"https://code.angularjs.org/1.5.3/angular-resource.min.js\"></script>                                                                                ");
webClient.println("    </head>                                                                                                                                                              ");
webClient.println("    <body background=\"https://c2.staticflickr.com/2/1645/25954118824_c4ce689f8d_b.jpg\">                                                                                                                                                               ");
webClient.println("        <div ng-app=\"magicPhotonChat\" ng-controller=\"chatController\">                                                                                                   ");
webClient.println("            <h1>Welkom to the magicPhoton chat app</h1>                                                                                                                  ");
webClient.println("            <div ng-repeat=\"chat in chatHistory\">                                                                                                                       ");
webClient.println("                <p>{{chat}}</p>                                                                                                                                          ");
webClient.println("            </div>                                                                                                                                                       ");
webClient.println("            <form>                                                                                                                                                       ");
webClient.println("            Message: <input name=\"postMessage\" id=\"postMessage\" ng-model=\"postMessage\">                                                                                 ");
webClient.println("                <input type=\"submit\" value=\"Send it!\" ng-click=\"post()\">                                                                                                ");
webClient.println("            </form>                                                                                                                                                      ");
webClient.println("        </div>                                                                                                                                                           ");
webClient.println("        <script>                                                                                                                                                         ");
webClient.println("           var app = angular.module('magicPhotonChat', []);                                                                                                              ");
webClient.println("           app.controller('chatController', [\"$scope\", \"$http\", function($scope, $http) {                                                                               ");
webClient.println("                                                                                                                                                                         ");
webClient.println("             var getUrl = \"https://api.particle.io/v1/devices/360018000247343339373536/chatHistory?access_token=da964c438300eeb67c8e8a100b7c791215fc5af3\";              ");  
webClient.println("             var postUrl = \"https://api.particle.io/v1/devices/360018000247343339373536/postMessage?access_token=da964c438300eeb67c8e8a100b7c791215fc5af3\";             ");
webClient.println("                                                                                                                                                                         ");
webClient.println("                  $http.get(getUrl).success(function(data){                                                                                                              ");
webClient.println("                      $scope.chatHistory  = data.result.split(',');                                                                                                      ");
webClient.println("                  });                                                                                                                                                    ");
webClient.println("              $scope.post = function() {                                                                                                                                 ");
webClient.println("                  $http.post(postUrl, {postMessage: $scope.postMessage}).success(function(data, status) {                                                                ");
webClient.println("                      // Get new message's                                                                                                                               ");
webClient.println("                      $http.get(getUrl).success(function(data){                                                                                                          ");
webClient.println("                          $scope.chatHistory  = data.result.split(',');                                                                                                  ");
webClient.println("                          $scope.postMessage = \"\";                                                                                                                      ");
webClient.println("                      });                                                                                                                                                ");
webClient.println("                  });                                                                                                                                                    ");
webClient.println("              }                                                                                                                                                          ");
webClient.println("              $scope.postMessage = \"Enter your message\";                                                                                                                ");
webClient.println("            }]);                                                                                                                                                         ");
webClient.println("        </script>                                                                                                                                                        ");
webClient.println("    </body>                                                                                                                                                              ");
webClient.println("</html>                                                                                                                                                                  ");

    webClient.flush();
    webClient.stop();
    delay(100);
}

