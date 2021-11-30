```
const axios = require("axios");
//const nodemailer = require("nodemailer");
//const { google } = require('googleapis');
const fs = require('fs');
const util = require('util'); 
const appendFile= util.promisify(fs.appendFile);

const authInfo = {
    USER: "유저이메일주고",
    REFRESH_TOKEN: "리프레시토큰",
    CLIENT_ID: "클라이언트아이디",
    CLIENT_SECRET: "클라이언트시크릿",
    CODE: "코드"
}

const scopes = [
    'https://mail.google.com/',
];

const SECRET_KEY = "비밀키";

function sendMail(req, transporter){
    return new Promise((resolve, reject) => {
            transporter.sendMail({
                from: `"${req.body['name']}" <${req.body['email']}>`, // sender address
                to: "iginganza@gmail.com", // list of receivers
                subject: `contact from ${req.body['name']}`, // Subject line
                text: `${req.body['message']}`, // plain text body
            }, (err, info)=>{
                if (err) reject(false); // or use rejcet(false) but then you will have to handle errors
                resolve(true);
            }
        );
    });
}

module.exports = async function (context, req) {    
    let VERIFY_URL = `https://www.google.com/recaptcha/api/siteverify?secret=${SECRET_KEY}&response=${req.body['g-recaptcha-response']}`;
    try{ 
        let recaptchaData = await axios({
            method: 'POST',
            url: VERIFY_URL
        });
        if(recaptchaData.data.success === false && recaptchaData.data.score < 0.6){
            context.res = {
                status: 400,
            };
            return;
        }

        let contactData = `
from"${req.body['name']}" <${req.body['email']}>
                message : ${req.body['message']}`;
        await appendFile('contact.txt', contactData, 'utf8');
        context.res = {
            status: 200
        };
    }catch(err){
        context.res = {
            status: 500,
        };
    }

    return; //메일 기능 사용하지 않음
    try{     
        const oauth2Client = new google.auth.OAuth2(
            authInfo.CLIENT_ID,
            authInfo.CLIENT_SECRET,
            "https://developers.google.com/oauthplayground"
        );
        oauth2Client.setCredentials({
            refresh_token: authInfo.REFRESH_TOKEN
        });

        const ACCESS_TOKEN = await oauth2Client.getAccessToken();
        let transporter = nodemailer.createTransport({
            service: 'gmail',
            auth: {
                type: 'OAuth2',
                user: authInfo.USER,
                accessToken: ACCESS_TOKEN,
                clientId: authInfo.CLIENT_ID,
                clientSecret: authInfo.CLIENT_SECRET,
                refreshToken: authInfo.REFRESH_TOKEN
            }
        });
        // send mail with defined transport object    
        await sendMail(req, transporter);
        context.res = {
            status: 200, /* Defaults to 200 */
        };
    }catch(err){
        context.res = {
            status: 500, /* Defaults to 200 */
        };
    }
}
```