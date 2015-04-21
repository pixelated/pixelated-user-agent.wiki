# Configuring and using SSL Certificates for LEAP provider

What?
------
A LEAP Provider will usually have those two endpoints:
* LEAP Web 
    * This is an interface for creating and managing accounts on provider. It usually runs on port 443.
    * [Click here for an example.](http://try.pixelated-project.org)
    * The SSL certificate and available services are listed on a provider.json file.
    * [Example of provider.json](https://try.pixelated-project.org/provider.json); Also, you can see that it points to where the LEAP API certificate and services are:

    `"ca_cert_uri": "https://try.pixelated-project.org/ca.crt",`
* LEAP API (+other services)
    * Those services are accessed using a Pixelated or [Bitmask]
(https://github.com/leapcode/bitmask_client) client. It usually runs on port 4430 with other ports and services.
    * [Browsers can't view it, but click here for an example.](https://api.try.pixelated-project.org:4430)

Which? How?!
------

* Official certificate
    * If the Web interface of your LEAP Provider loads on your browser without warnings, then your provider probably bought a certificate signed by an official SSL CA. No need for additional parameters for Pixelated. Just run and have fun!
* Self signed
    * Self signed certificates will give browser warnings, but this is not a problem. The point is that we now need to check them manually. You can either ask for the provider to give a CA or [download it using your browser!](http://superuser.com/questions/97201/how-to-save-a-remote-server-ssl-certificate-locally-as-a-file)
    * Please note that you have to be careful when doing this to make sure that you are using the right certificate. If you trust on a wrong certificate your connection could be subject to a [man-in-the-middle attack](https://en.wikipedia.org/wiki/Man-in-the-middle_attack).
    * There is also an option to use the certificate fingerprint. This way you don't need to download it and checking will be easier. [How to get a SSL fingerprint?] (http://stackoverflow.com/questions/12214467/how-to-obtain-signing-certificate-fingerprint-sha1-for-oauth-2-0-on-android)
    * After getting the fingerprint or certificate, use one of those options:
        * -lc <leap-provider.crt>, --leap-provider-cert <leap-provider.crt>
        * -lf <leap provider certificate fingerprint>, --leap-provider-cert-fingerprint <leap provider certificate fingerpr
            * Fingerprint should be pasted in the format XX:YY:ZZ:...

Got it?
-------
If you still have problems, feel free to [contact us!](https://pixelated-project.org/#contact)