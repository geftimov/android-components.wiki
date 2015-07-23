##InactivityTimer

(Timer that triger the listener after milliseconds of inactivity.)

<br/>
####If you want to use :

[InactivityTimer.java](https://github.com/geftimov/android-components/blob/master/components/src/main/java/com/eftimoff/components/time/inactivity/InactivityTimer.java)
<br/>
[InactivityTimerListener.java](https://github.com/geftimov/android-components/blob/master/components/src/main/java/com/eftimoff/components/time/inactivity/InactivityTimerListener.java)

####Sample:

    public class InactivityTimerActivity extends AppCompatActivity {

    private InactivityTimer inactivityTimer;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_empty);

        inactivityTimer = InactivityTimer.getInstance(10 * 1000);
        inactivityTimer.setInactivityTimerListener(new InactivityTimerListener() {
            @Override
            public void onDone() {
                Toast.makeText(InactivityTimerActivity.this, "Times up.", Toast.LENGTH_SHORT).show();
            }
        });
    }

    @Override
    public void onUserInteraction() {
        inactivityTimer.resetTimer();
    }

    @Override
    public void onResume() {
        super.onResume();
        inactivityTimer.resetTimer();
    }

    @Override
    public void onStop() {
        super.onStop();
        inactivityTimer.stopTimer();
    }
}