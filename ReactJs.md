#Starting point
https://reactjs.org/tutorial/tutorial.html

# start new project
npx create-react-app my-app

cd my-app
npm start

Browser should pop up at http://localhost:3000/ with a circling react logo

# use svgs
## import
import { ReactComponent as MetamaskIcon } from "./Icons/metamask.svg";
import { ReactComponent as WalletConnectIcon } from "./Icons/walletconnect.svg";
## declare
const meatamaskIcon = <Icon component={MetamaskIcon} />
const walletConnectIcon = <Icon component={WalletConnectIcon} />
## usage
<div>
{meatamaskIcon}
</div>

# browser inspecting
add the extension: [react broser extension](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
press F12 on your browser and go to react:

![image](https://user-images.githubusercontent.com/31065571/161032335-617a57e9-d92a-4ba6-b645-9058d113d01f.png)
