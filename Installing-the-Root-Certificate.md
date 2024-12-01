In order to make HTTPS connections working via WebOne proxy, it's need to install the proxy server's **Root Certificate Authority**. Otherwise you'll get SSL connection failure or warning messages (depending on used client software). With root certificate been installed, connections should perform successfully. Also you can bypass the certificate check by opening all web sites by `http://` protocol, and WebOne will enable access via plain HTTP.

This article explains only about the CA Root Certificate. Other SSL-related things are explained in separate article. See also: [[HTTPS and SSL]].

## Where it is located
The Root Certificate can be downloaded from proxy server's status page:

![CA-IE6](https://github.com/user-attachments/assets/03da4538-5436-4363-81ba-609eb2df4694)

## Microsoft Internet Explorer
Just download it to disk, open, and click **Install Certificate**. Sometimes it's need to set up it as **Trusted Root Certificate Authority** if automatic kind detection fails.

![Root Certificate](https://github.com/user-attachments/assets/dbcfcf88-0e65-4f01-a3d8-c44b70c93380)

Many MS Windows applications, such as mIRC, Miranda, MSN/Windows Messenger, will also use this certificate for secure connections through proxy.

## Microsoft Internet Explorer for Macintosh
Just click the link, and follow Certificate Authority accepting wizard instructions.

Unlike Windows Internet Explorer, IE:Mac does not installing certificate to system database, so other applications will not use it. For Apple MacOS X, see [Safari steps](#apple-safari-google-chrome-macos-x).

## Microsoft Internet Explorer for Windows 3.11
Seems that it lacks support for installing CAs from files, but it still can accept WebOne CA if it is manually imported to "Extended" Registry used by 16-bit MSIE 5.0 (the registry keys structure is identical to used by 32-bit MSIE 3.0). Download the root certificate file, and open it in an hexadecimal editor. Then run MSIE Registry Editor, located at `C:\WINDOWS\SYSTEM\REGEDT16.exe`. Open `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\CertificationAuthorities\` key, and create a key for `WebOne Certificate Authority 123`, where _123_ is your CA number (can be read from CA file by opening it in a modern OS). The `CACert` binary value is place for contents of your `WebOneCA.crt` file (nearly 1000 bytes). Other values should be set similar to other root certificates.

Hint: you can copy `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\CertificationAuthorities\WebOne Certificate Authority 123` registry contents from an machine with Windows 95 or NT 4.0 and MSIE 3.0, where the certificate is already installed. REGEDT16 can import REGEDIT 4.0 `.REG` files.

## Netscape Navigator 4.x
Just click the link, and Navigator will start Certificate Authority accepting wizard. Follow its instructions.

## Mozilla Firefox
Download the certificate, then go **Tools** -> **Options** -> **Advanced** -> **Encryption**, click **View Certificates**, go to **Authorities** tab and click **Import** button. Then choose the downloaded file, and click **Open**. Firefox will ask about how you trust the certificate. Choose first checkmark.

![CA-Fx2](https://github.com/user-attachments/assets/b013b2d7-f6fb-4088-b9aa-85f10133b01d)

## Mozilla Suite, Netscape 6.x, 7.x, SeaMonkey
The instructions are in the middle between Netscape 4 and Firefox. Some Mozilla versions are displaying import dialog window after click on CA download link, some are needing to import it manually from downloaded file via **Edit** -> **Preferences** -> **Privacy & Security** -> **Certificates** -> **Manage Certificates** -> **Authorities** -> **Import**.

## Opera
Download the file to disk. Go to **Tools** -> **Preferences** -> **Advanced** -> **Security**, click **Manage Certificates**, go to **Authorities**, and click **Import**. Then choose the downloaded file, and click **View** button. The certificate will be displayed. Check the "**Allow connections to sites using the certificate**" mark (if it is not previously checked), and uncheck the "**Warn me before using this certificate**" mark.

Some versions of Opera are displaying the described dialogue window after click on the CA file link. So it's enough to import the certificate via that window.

![CA-O9](https://github.com/user-attachments/assets/5f879227-42ff-4208-bea5-64b00744f111)

## Apple Safari, Google Chrome (Windows)
The steps are identical to Microsoft Internet Explorer as they are using Windows certificate database.

## Apple Safari, Google Chrome (MacOS X)
Download the file to your hard disk. Then open **Keychain Access** utility application. Look at keychains list, it should contain **X509Anchors** keychain. If not, add it to list: Select **Add Keychain...** from the **File** menu. In the resulting dialog box, select the **X509Anchors** keychain found at `/System/Library/Keychains/X509Anchors` and click **Open**. If the keychain is grayed out, it has already been added to the list of keychains in Keychain Access.

Note: the keychain list is hidden by default. Click one of these buttons to show it: 
![Show Keychains Tiger](https://github.com/user-attachments/assets/66344248-2406-4c2e-9b26-a245fb6fd801) 
![Show Keychains Panther](https://github.com/user-attachments/assets/e69623e6-dfca-4812-9c66-5e0f973292c7).

Then import it to **X509Anchors** keychain.

![CA-OSX](https://github.com/user-attachments/assets/1c4f0010-abda-40c8-9d66-4a38d1b69c40)

Many MacOS X applications, such as Microsoft Messenger, will also use this certificate for secure connections through proxy.

## Google Android
Just open download link and follow instructions displayed by Android OS. The certificate will be used by all Android applications to establish secure connections through proxy.

## Windows Mobile
Windows Mobile have very strange way of [installing CA certificates](https://web.archive.org/web/20080115201321/http://www.microsoft.com/technet/solutionaccelerators/mobile/deploy/msfp_d.mspx) to PDA. They're installing from CAB files, not CER/CRT. You will need PEM-encoded root certificate file. It is `http://proxy:8080/WebOneCA.pem` file or file located at `/etc/webone.conf.d/ssl.crt`, not the default `http://proxy:8080/WebOneCA.crt` or `http://proxy:8080/!ca` (they are in DER format).

1. Create an XML file, called `_setup.xml`, with the following contents:
```XML
<wap-provisioningdoc>
   <characteristic type="CertificateStore">
     <characteristic type="ROOT">
       <characteristic type="certhash">
          <parm name="EncodedCertificate" value="base64encodedcert"/>
       </characteristic>
     </characteristic>
   </characteristic>
</wap-provisioningdoc>
```
2. Open the WebOne CA certificate file, and look to **Thumbprint in the Field** property (at **Details** tab). Copy the contents.
3. Replace `certhash` in XML with the certificate thumbprint without spaces.
4. Open the WebOne CA certificate file using a text editor, and copy its content except `BEGIN CERTIFICATE` and `END CERTIFICATE` lines.
5. Replace `base64encodedcert` in XML with the root certificate body.
6. Compile the CAB package using command prompt: `makecab _setup.xml <filename>.cab` (you may specify any name of the CAB file).
7. Copy the CAB file to PDA, and install it by opening in **Explorer** application.
8. Result of installation can be checked by looking to **Start>Settings>Security>Certificates>Root** control panel of PDA.

The certificate will be used by Pocket Internet Explorer and some other applications that use system certificate storage.

---

## What if I see an error message not related to certificate?
If you can't get access to HTTPS web sites via WebOne even after successful import of CA certificate, and you're seeing attempts to open the site through the proxy in WebOne log (otherwise you have mistakes in client configuration - it tries to connect directly to Internet), see [this article](https://github.com/atauenis/webone/wiki/HTTPS-and-SSL) about known problems and their troubleshooting.