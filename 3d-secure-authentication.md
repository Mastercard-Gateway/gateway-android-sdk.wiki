# 3-D Secure Authentication

## Registering the Custom Activity
To support 3-D Secure 1.0 transactions, the Gateway SDK provides an activity you may include in your app to help display HTML content and handle web-page redirects. You must first add the activity to your `AndroidManifest.xml` file:

```xml
<activity
    android:name="com.mastercard.gateway.android.sdk.Gateway3DSecureActivity"
    android:label="@string/gateway_3d_secure_authentication" />
```

## Implementation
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
For added convenience, you may instead use the 2 static helper methods provided by the `Gateway` class to manage the lifecycle of the activity. After you have received a CARD_ENROLLED response from the Check 3DS Enrollment method, you may call:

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
