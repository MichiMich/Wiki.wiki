#Starting point
https://reactjs.org/tutorial/tutorial.html

# start new project
npx create-react-app my-app

cd my-app
npm start

Browser should pop up at http://localhost:3000/ with a circling react logo

# browser inspecting
add the extension: [react broser extension](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
press F12 on your browser and go to react:

![image](https://user-images.githubusercontent.com/31065571/161032335-617a57e9-d92a-4ba6-b645-9058d113d01f.png)

# Router

Using multipile pages and/or navbar and showing the right content for them works with the BrowserRouter in Reactjs.

## Code example
Here is the code of the App.tsx file:
```
import { Home } from "./components/Home";
import LinkOriginal from "./components/Link";
import MasterChiefOriginal from "./components/Halo/MasterChief";
import SunDownTree from "./components/SunDownTree";
import SnowOwl from "./components/Owls/SnowOwl";
import { BrowserRouter, Routes, Route } from "react-router-dom";
import { MasterChiefAdapted } from "./components/Halo/MasterChiefAdapted";
import { LinkSeries } from "./components/Link/Series";

function App() {
  return (
    <>
      {/* define available routes, can be accessed by the a and href tag then */}
      <BrowserRouter>
        <Routes>
          {/* <Route index element={<Home />} /> */}
          <Route path="/LinkSeries" element={<LinkSeries />} />
          <Route path="/MasterChief" element={<MasterChiefOriginal />} />
          <Route path="/SunDownTree" element={<SunDownTree />} />
          <Route path="/" element={<Home />} />
          <Route path="/MasterChiefAdapted" element={<MasterChiefAdapted />} />
          <Route path="/SnowOwl" element={<SnowOwl />} />
          <Route path="/Link" element={<LinkOriginal />} />
        </Routes>
      </BrowserRouter>
    </>
  );
}

export default App;
```

## Server settings - 404 error after build
If the build was done with ```npm run build``` and the data was transferred to a server, it will most likely result
in a 404 error by trying to access the subpaths like `yourWebsite.com/wantedpath`. This is the case because
we need to tell the server to search at the index.html for the routing. 
Create a new file called `.htaccess` with the following content:

```
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /subdirectory
RewriteRule ^index\.html$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-l
RewriteRule . /index.html [L]
</IfModule>
```
and place it on the server. Routing should work fine now



# use svgs
## import
import { ReactComponent as MetamaskIcon } from "./Icons/metamask.svg";
import { ReactComponent as WalletConnectIcon } from "./Icons/walletconnect.svg";
## declare
const meatamaskIcon = <Icon component={MetamaskIcon} />
const walletConnectIcon = <Icon component={WalletConnectIcon} />

# dynamic created svg
if a svg is dynamically created in reactjs and needs to be shown the `<img src={yourCreatedSvg}/>` only showed a broken image. This did the trick:
`<img src={`data:image/svg+xml;utf8,${dyncreatedApe}`} />`

# Moralis web3
## install moralis
npm i react-moralis
## install dependencies
### moralis:
`npm i magic-sdk`
### metamask/moralis enableWeb3:
`npm i @metamask/detect-provider`
`npm i @web3-react/walletconnect-connector`
### walletconnect
`npm install @walletconnect/web3-provider`
## use moralis - example
### start it at your app
![image](https://user-images.githubusercontent.com/31065571/161033506-cf8b5dff-4e2f-4c5a-ba77-07f65438ed59.png)
### use it here at Account.js
`import { useMoralis } from "react-moralis";
function Account() {
    const { Moralis, isAuthenticated, authenticate, enableWeb3, account, logout } = useMoralis();
}`


## usage
<div>
{meatamaskIcon}
</div>

# using Enums
the content of the Notification function here changes depending on the account status (coming from moralis)
`const SERVICE_APE_STATES = {
    connect: <p>hallo</p>,
    joinRaffle: <p>ciao</p>
}

function Notification(choosenApe) {

    const { user, isWeb3Enabled, isWeb3EnableLoading, authenticate, isAuthenticated, isAuthenticating, account, logout } = useMoralis();

    var choosenApe = 'connect'

    if (account) {
        choosenApe = 'joinRaffle'
    }

    return (
        <>
            <div>
                {SERVICE_APE_STATES[choosenApe]}
            </div>
        </>
    );
}

`
default 'hallo' is shown, if we connect with wallet it shows 'ciao'


