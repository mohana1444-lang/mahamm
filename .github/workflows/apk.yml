name: Build APK
on: [push, workflow_dispatch]
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - run: |
          mkdir -p assets out/c
          cat > AndroidManifest.xml <<'E1'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android" package="com.mahamm.ai">
          <uses-permission android:name="android.permission.INTERNET"/>
          <application android:label="مهامي الذكية" android:theme="@android:style/Theme.DeviceDefault.NoActionBar">
          <activity android:name=".MainActivity" android:exported="true" android:windowSoftInputMode="adjustResize">
          <intent-filter><action android:name="android.intent.action.MAIN"/><category android:name="android.intent.category.LAUNCHER"/></intent-filter>
          </activity></application></manifest>
          E1
          cat > MainActivity.java <<'E2'
          package com.mahamm.ai;
          import android.webkit.WebView;
          import android.webkit.WebChromeClient;
          public class MainActivity extends android.app.Activity {
            protected void onCreate(android.os.Bundle b) {
              super.onCreate(b);
              WebView w = new WebView(this);
              w.getSettings().setJavaScriptEnabled(true);
              w.getSettings().setDomStorageEnabled(true);
              w.setWebChromeClient(new WebChromeClient());
              w.loadUrl("file:///android_asset/index.html");
              setContentView(w);
            }
          }
          E2
          cat > assets/index.html <<'E3'
          <meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
          <style>body{direction:rtl;font:18px sans-serif;padding:14px}input,button{font:inherit;padding:10px;margin:4px 0}input{width:100%;box-sizing:border-box}</style>
          <h2>مهامي الذكية</h2>
          <input id="g" placeholder="اكتب مهمتك">
          <button id="ai">قسّمها بالذكاء الاصطناعي</button> <button id="add">أضف</button>
          <div id="m"></div><div id="l"></div>
          <input id="k" type="password" placeholder="مفتاح Gemini API">
          <script>
          var t=JSON.parse(localStorage.t||'[]');
          k.value=localStorage.k||'';k.oninput=function(){localStorage.k=k.value.trim()};
          function draw(){localStorage.t=JSON.stringify(t);l.innerHTML='';
          t.forEach(function(x,i){var p=document.createElement('p'),s=document.createElement('span'),b=document.createElement('button');
          s.textContent=(x.d?'✅ ':'⬜ ')+x.x+' ';s.onclick=function(){x.d=!x.d;draw()};
          b.textContent='حذف';b.onclick=function(){t.splice(i,1);draw()};
          p.append(s,b);l.append(p)})}
          add.onclick=function(){if(g.value.trim()){t.push({x:g.value.trim()});g.value='';draw()}};
          ai.onclick=async function(){
          if(!g.value.trim()||!k.value.trim()){m.textContent='اكتب المهمة وأضف المفتاح';return}
          m.textContent='انتظر…';
          try{var r=await fetch('https://generativelanguage.googleapis.com/v1beta/models/gemini-flash-lite-latest:generateContent',{method:'POST',headers:{'x-goog-api-key':k.value.trim()},body:JSON.stringify({contents:[{parts:[{text:'قسّم المهمة إلى خطوات قصيرة بالعربية، كل خطوة في سطر دون مقدمة: '+g.value}]}]})});
          var j=await r.json();if(!r.ok)throw Error(j.error.message);
          j.candidates[0].content.parts[0].text.split('\n').forEach(function(s){if(s.trim())t.push({x:s.trim()})});
          g.value='';m.textContent='';draw()}catch(e){m.textContent='خطأ: '+e.message}};
          draw();
          </script>
          E3
          BT=$(ls -d $ANDROID_HOME/build-tools/* | sort -V | tail -1)
          AJ=$ANDROID_HOME/platforms/android-34/android.jar
          $BT/aapt2 link -o out/a.apk -I $AJ --manifest AndroidManifest.xml -A assets --min-sdk-version 24 --target-sdk-version 34 --version-code 1 --version-name 1.0
          javac -source 8 -target 8 -classpath $AJ -d out/c MainActivity.java
          $BT/d8 --min-api 24 --lib $AJ --output out out/c/com/mahamm/ai/*.class
          zip -qj out/a.apk out/classes.dex
          $BT/zipalign -f 4 out/a.apk out/b.apk
          keytool -genkeypair -keystore key.jks -storepass android -keypass android -alias k -keyalg RSA -validity 10000 -dname CN=Mahamm
          $BT/apksigner sign --ks key.jks --ks-pass pass:android --out mahamm.apk out/b.apk
      - uses: actions/upload-artifact@v4
        with:
          name: mahamm-apk
          path: mahamm.apk
