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


