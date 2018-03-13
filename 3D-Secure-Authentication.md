# 3-D Secure Authentication

## Basic 3-D Secure Transaction Flow Diagram

![3DS Flow](images/3ds-flow.png "3DS Flow")

## Registering the Custom Activity
To support 3-D Secure 1.0 transactions, the Gateway SDK provides an activity you may include in your app to help display HTML content and handle web-page redirects. You must first add the activity to your `AndroidManifest.xml` file:

```xml
<activity
    android:name="com.mastercard.gateway.android.sdk.Gateway3DSecureActivity"
    android:label="@string/gateway_3d_secure_authentication" />
```

## Web View Implementation
There are 2 options for implementing the custom activity into your app. For simplicity, we are illustrating the solution using `pageGenerationMode = 'SIMPLE'`

#### Option 1
After checking if the card is enrolled in 3DS, you should provide the activity with the HTML returned in the `3DSecure.authenticationRedirect.simple.htmlBodyContent` field. You may also optionally provide a custom title to display in the toolbar:

```java
Intent intent = new Intent(this, Gateway3DSecureActivity.class);
intent.putExtra(Gateway3DSecureActivity.EXTRA_HTML, html);
intent.putExtra(Gateway3DSecureActivity.EXTRA_TITLE, title); // optional

startActivityForResult(intent, YOUR_3DS_REQUEST_CODE);
```

The authentication lifecycle will take place within the `WebView` contained in this activity and a status message (or error) will be returned to the calling activity. To capture this return data, you should override the `onActivityResult()` method within your activity:

```java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    if (requestCode == YOUR_3DS_REQUEST_CODE) {
        if (resultCode == Activity.RESULT_OK) {
            // check for error
            String errorMessage = data.getStringExtra(Gateway3DSecureActivity.EXTRA_ERROR);
            if (errorMessage != null) {
                // TODO handle 3DS error
                return;
            }

            // get the basic transaction details
            String threeDSecureId = data.getStringExtra(Gateway3DSecureActivity.EXTRA_3D_SECURE_ID);
            String summaryStatus = data.getStringExtra(Gateway3DSecureActivity.EXTRA_SUMMARY_STATUS);

            // TODO handle 3DS complete
        } else {
            // TODO handle 3DS cancel
        }
    } else {
        super.onActivityResult(requestCode, resultCode, data);
    }
}
```

#### Option 2
For added convenience, you may instead use the 2 static helper methods provided by the `Gateway` class to manage the lifecycle of the activity:

```java
String html = "<html>HTML returned from Gateway Check 3DS Enrollment method</html>";
String title = "Title shown in toolbar"; // optional

Gateway.start3DSecureActivity(activity, html, title);
```

To simplify handling the callback lifecycle of the activity, you should also implement the `Gateway3DSecureCallback` interface and use the following handler method during `onActivityResult()`:

```java
public class YourActivity extends AppCompatActivity implements Gateway3DSecureCallback {

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        if (Gateway.handle3DSecureResult(requestCode, resultCode, data, this)) {
            return;
        }

        super.onActivityResult(requestCode, resultCode, data);
    }

    @Override
    public void on3DSecureCancel() {
        // TODO handle 3DS cancel
    }

    @Override
    public void on3DSecureError(String errorMessage) {
        // TODO handle 3DS error
    }

    @Override
    public void on3DSecureComplete(String summaryStatus, String threeDSecureId) {
        // TODO handle 3DS complete
    }
}
```

## Transaction Process

### Check Enrollment Status
After updating a session with card details using the Gateway SDK, your applications should check with the gateway to see if the card is enrolled in 3-D Secure. Not doing so could result in the payment being declined if the card is enrolled in 3-D Secure. This is accomplished through your merchant service which calls the Gateway API to check enrollment. At the time you are checking enrollment, you should provide a redirect url that points to your Merchant Service.

### Handling 3-D Secure redirect
When 3-D Secure authentication completes, the Issuer's ACS will redirect the phone's browser to the URL provided during **Check Enrollment Status**. For apps using the Gateway SDK, this is expected to be a URL to a page hosted by your merchant service. That page should accept the `PaRes` data from the redirect and process it with the Gateway using the Process ACS Result method. The response data from this call should be placed in a mobile-specific redirect URL containing `summaryStatus` and `3DSecureID`. The structure of that URL should be `gatewaysdk://3dsecure?summaryStatus=&3DSecureId=`. This is the URL pattern that signals to the Gateway3DSecureActivity that 3-D Secure authentication is complete and the result has been processed.
