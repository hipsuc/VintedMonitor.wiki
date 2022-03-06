# About the project

The main goal is to make an open-source `monitor` for the website [vinted](https://www.vinted.fr/).

# Installation

You will need [Python3+](https://www.python.org/downloads/) and pip installed on your computer.

To install the dependencies, navigate to the cloned directory in Terminal or Command Prompt and use the command :

`pip install -r requirements.txt`

# Basic steps

1. Clone or Download the repository

* Clone:

`git clone https://github.com/hipsuc/VintedMonitor.git`


* Download: Click on the green `Code` button and click on `Download ZIP`. Then unzip this folder

2. Perform the installation described in #Installation.

3. Start editting the `config.json` file to your specifications.
* "webhook_link": "yourWebhookLink", for your discord webhook link.
* "webhook_avatar": "yourWebhookAvatar", for your image on your webhook.
* "webhook_name": "yourWebhookName", for the name on your webhook.
* "delay": 20 for the delay in seconds between each request you can keep 20.

4. Edit the `tasks.csv` to your specifications.

![image](https://user-images.githubusercontent.com/86619424/156455565-2f8b53b7-e837-4165-83c9-dc93f78f9c07.png)

* keyword : Will be your research query for example if you need to search new balance 327 just put new balance 327.
* filter [optional] : To help your research just put the specific word in your keyword for example dunk low university blue , put dunk.
* rpp : How many results per page but use default setting 10.
* min_price [optional] : Minimum price of the article.
* max_price [optional] : Maximum price of the article.
* sizes [optional] : Size filter, use the format `size1;size2;size3`.
* min_seller_eval [optional] : Minimum seller evaluation , how many evaluations does the seller have right now.
* min_seller_mark [optional] : Minimum seller mark , the mark is between 0 and 1 , with 1 the best.
* proxies [optional] : If you want to use proxies , just call the proxies file name. If you want to run on localhost let it empty.
* webhook [optional] : Custom webhook for each task. If you let it empty, it will use the webhook in your config.json file.

5. Edit the `proxies/proxies.txt`

"username:password:server:port" will have to be in this format

6. Final step , Run the Python file `main.py`. You can use the following command:

`python main.py`

NOTE: The script needs to be running continuously for it to keep monitoring websites. As such, you should host it on a server.

## Thanks 

If you enjoyed the project , you can leave a star ⭐ 