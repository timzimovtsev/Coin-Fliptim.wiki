Welcome to the Coin-Fliptim wiki!

Tegin Coin-Flip api, mis on mõeldud inimestele kellel on hasartmängude sõltuvus. 👍 

Kommentaarid koodi kohta. 

ArrowHandler:See klass on mõeldud ekraanil oleva noole kohta mida tuleb näpuga liigutada, et münt keerlema panna.

1: class ArrowHandler {

private AnimationDrawable arrow;
private ImageView view;
private TextView slide;
private Resources resources;

ArrowHandler(Resources resources, ImageView view, TextView slide){
    this.view = view;
    this.slide = slide;
    this.resources = resources;
}
2: Seda funktsiooni kasutatakse liikuva noole loomiseks, et näidata puudutust ekraanil.

void animateArrow(){

    slide.setText(resources.getString(R.string.SlideToRoll));
    view.setBackgroundDrawable(null);
    view.setBackgroundResource(R.drawable.ic_arrow_slide);
    arrow = (AnimationDrawable) view.getBackground();
    arrow.start();
}
3: See funktsioon peatab liikuva noole ekraanil

void stopArrow(){

    arrow.stop();
    view.setBackgroundDrawable(null);

}
CoinHandler: See klass Juhib mündi animatsiooni ja uuendab atribuute ning vaatab, et mäng töötab korralikult.

1:class CoinHandler {

private SharedPreferences mSharedPreferences;
private Context context;
private ImageView view,match;
private TextView prediction,outcome,current,high,sequence;
private RadioGroup radio;
private AnimationDrawable coin;
private StringBuilder sequenceBuilder;
private String predictionString;


private int highScore, currentScore;

private Random random;
private int predict,side;
private boolean allow;
private Resources resources;


CoinHandler(Resources resources, Context context, ImageView view, ImageView match, TextView prediction,
            TextView outcome, TextView current, TextView high, RadioGroup radio, TextView sequence)
{


    this.resources=resources;
    this.context=context;
    mSharedPreferences = context.getSharedPreferences("mSharedHighscore", Context.MODE_PRIVATE);
    this.view = view;
    this.match = match;
    this.prediction = prediction;
    this.outcome = outcome;
    this.current = current;
    this.high = high;
    this.radio = radio;
    this.sequence = sequence;
    sequenceBuilder = new StringBuilder();
    highScore = mSharedPreferences.getInt("mSharedHighscore",Context.MODE_PRIVATE);
    currentScore = side = 0;
    allow = true;
    random = new Random();

}
2:See funktsioon loob liikuva mündi

void rollCoin(){

    view.setImageDrawable(null);
    view.setBackgroundResource(R.drawable.ic_coin_roll);
    coin = (AnimationDrawable) view.getBackground();
    coin.start();
}
3: See funktsioon peatab liikuva mündi

private void stopCoin(){

    coin.stop();
    view.setBackgroundDrawable(null);
}
4:See funktsioon simureelib liiguvat münti õhus

void flipCoin(){

    TranslateAnimation flip = new TranslateAnimation(0,0,0,-100);
    flip.setDuration(1000);
    flip.setRepeatCount(1);
    flip.setStartOffset(0);
    flip.setRepeatMode(2);
    flip.setFillAfter(true);
    view.startAnimation(flip);
    flip.setAnimationListener(new Animation.AnimationListener(){
        @Override
        public void onAnimationStart(Animation animation) {

            allow = false;
        }
        @Override
        public void onAnimationRepeat(Animation animation) {
        }
        @Override
        public void onAnimationEnd(Animation animation) {

            setCoin();
            setOutcome();
            prediction.setText(resources.getString(R.string.tapToPredict));
            radio.clearCheck();
            allow = true;


        }
5:Seda funktsiooni kasutatakse mündi väärtuse määramiseks

private void setCoin(){

    stopCoin();
    side = random.nextInt(2);
    if(side == 0){
        view.setBackgroundResource(R.drawable.heads);
        outcome.setText(resources.getString(R.string.heads));
        predictionString = resources.getString(R.string.headsCharacter);

    }
    else{
        view.setBackgroundResource(R.drawable.tails);
        outcome.setText(resources.getString(R.string.tails));
        predictionString = resources.getString(R.string.tailsCharacter);
    }
6: Seda funktsiooni kasutatakse kasutaja prognoosi määramiseks

void setPrediction(int p){

    predict = p;
    if(predict == 0){
        prediction.setText(R.string.youPredictedHeads);

    }
    else{
        prediction.setText(R.string.youPredictedTails);
    }
7: Seda funktsiooni kasutatakse ennustuse tulemuste määramiseks

private void setOutcome(){

    if(predict == side){
        sequenceBuilder.append(predictionString);
        currentScore++;
        if(currentScore > highScore){
            highScore = currentScore;
            SharedPreferences.Editor editor = mSharedPreferences.edit();
            editor.putInt("mSharedHighscore",highScore);
            editor.commit();
            Toast toast = Toast.makeText(context,resources.getString(R.string.CongratulationsNewHighscore), Toast.LENGTH_SHORT);
            toast.show();
        }
        current.setText(Integer.toString(currentScore));
        high.setText(Integer.toString(highScore));
        match.setBackgroundResource(R.drawable.won);
        sequence.setText(sequenceBuilder.toString());

    }
    else{
        if(currentScore > highScore){
            highScore = currentScore;
            SharedPreferences.Editor editor = mSharedPreferences.edit();
            editor.putInt("mSharedHighscore",highScore);
            editor.commit();
            Toast toast = Toast.makeText(context,resources.getString(R.string.CongratulationsNewHighscore), Toast.LENGTH_SHORT);
            toast.show();
        }
        sequenceBuilder.setLength(0);
        currentScore = 0;
        current.setText(Integer.toString(currentScore));
        high.setText(Integer.toString(highScore));
        match.setBackgroundResource(R.drawable.lost);
        sequence.setText(sequenceBuilder.toString());
    }
8: Seda funktsiooni kasutatakse mõne funktsiooni väljalülitamiseks

public boolean getAllowance(){ return allow; }

9: Seda funktsiooni kasutatakse MainScore'is HighScore'i siirde salvestamiseks

public String getHighScore(){ return String.valueOf(highScore); }

MainActivity****Põhitegevus kontrollib mängu loogikat.

1: public class MainActivity extends AppCompatActivity {

private static final String STATE_COUNTER = "counter";

private int mCounter;
private GestureDetector gestureDetector;

private ImageView empty,arrow;
private TextView slide;
private ArrowHandler arrowHandler;

private RadioGroup radio;
private ImageView coin,match;
private TextView prediction,outcome,current,high,sequence;
private CoinHandler coinHandler;

}
2: See funktsioon rakendab rakenduse loomisel kõiki põhilisi funktsioone

@Override protected void onCreate(Bundle savedInstanceState) { super.onCreate(savedInstanceState); if (savedInstanceState!= null){ mCounter = savedInstanceState.getInt(STATE_COUNTER,0); } setContentView(R.layout.activity_main); onDetectGesture(); }

@Override
protected void onSaveInstanceState(Bundle outState) {
    super.onSaveInstanceState(outState);
    outState.putInt(STATE_COUNTER,mCounter);
}
3: See funktsioon on selleks et tuvastada puudutust ekraanil.

private void onDetectGesture(){ CustomGestureDetector customGestureDetector = new CustomGestureDetector(); gestureDetector = new GestureDetector(this, customGestureDetector);

    empty = (ImageView) findViewById(R.id.empty_image_view);
    empty.setOnTouchListener(new View.OnTouchListener() {
        @Override
        public boolean onTouch(View v, final MotionEvent event) {
            gestureDetector.onTouchEvent(event);
            return true;
        }
    });
4: See funktsioon on selleks et sisemine klaas tuvastaks puudutust.

class CustomGestureDetector extends GestureDetector.SimpleOnGestureListener {

    @Override
    public boolean onFling(MotionEvent e1, MotionEvent e2, float velocityX, float velocityY) {

        if (coinHandler.getAllowance()) {
            coinHandler.rollCoin();
            coinHandler.flipCoin();
            arrowHandler.stopArrow();
            slide.setText("");
        }
        return true;
    }
5: See funktsioon rakendab kogu funktsiooni pärast kasutajaliidese laadimist

@Override protected void onStart(){ super.onStart(); init(); }

@Override
protected void onPause() {
    super.onPause();
}
6: See funktsioon käivitab protsessi

private void init(){

    empty = findViewById(R.id.empty_image_view);
    arrow = findViewById(R.id.arrow_image_view);
    coin = findViewById(R.id.coin_image_view);
    slide = findViewById(R.id.slide_text_view);
    match = findViewById(R.id.match_image_view);
    prediction = findViewById(R.id.predict_text_view);
    outcome = findViewById(R.id.outcome_text_view);
    current = findViewById(R.id.current_text_view);
    high = findViewById(R.id.high_text_view);
    radio = findViewById(R.id.predict_radio_group);
    sequence = findViewById(R.id.sequenceTextView);

    arrowHandler = new ArrowHandler(getResources(),arrow,slide);
    coinHandler = new CoinHandler(getResources(),getApplicationContext(),coin,match,prediction,outcome,current,high,radio,sequence);
    high.setText(coinHandler.getHighScore());

}
7: See funktsioon käivitab protsessi.

private void start(int predict){

    outcome.setText(null);
    match.setBackgroundResource(R.drawable.arrow_0);

    if (coinHandler.getAllowance()) {
        arrowHandler.animateArrow();
        coinHandler.setPrediction(predict);
    }
8: See funktsioon määrab valitud prognoosi

public void selectHeads (View view){ start(0);

}
public void selectTails (View view) {

    start(1);
}
Styles.xml

1: Põhi rakenduse teema.

style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">

2: Tuuni oma teemat siin

item name="colorPrimary">#455A64 #607D8B #FFC107 </style>