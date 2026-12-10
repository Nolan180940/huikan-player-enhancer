# Console 粘贴代码

> 不想装插件？直接在浏览器 Console 里粘贴代码即可。

## 使用方法

1. 用 Edge / Chrome 打开 [看看新闻](https://live.kankanews.com/huikan?id=10)
2. 等页面加载完成（几秒）
3. 按 **F12** → **Console** 标签 → 粘贴代码 → 回车
4. 看到 `✅ 已就绪` 即可使用

> ⚠️ 刷新页面后需要重新粘贴。切换频道不受影响。

---

## 模式 A：直播 + 回放（v0.34，推荐）

点击左侧节目列表中的历史节目即可回看，支持进度条拖动。

> v0.18 说明：页面结构变化后，旧版"从直播播放器 URL 获取播放凭证"已失效。
> 新版改为凭证自举：从当天带回看地址的节目（如《体育新闻》）的 `shift_address`
> 解析出有效播放凭证，用于直播与回看。

```js
// SMGTV 直播 + 回放 — Console 版 (v0.34)
(function(){
    var v=document.querySelector('.huikan').__vue__;
    if(!v){console.error('[SMGTV] 未找到Vue组件');return}

    // ===== 1. 修补版权字段 =====
    // v0.23: 页面会定时重建 currentProgramList（新对象的 can_review=0），
    // 而页面自身的 changeProgram 开头就是 if (0!==can_review||1===play) 才继续，
    // 所以必须持续重贴字段，否则点历史节目会无反应。
    function fix(o){if(!o)return;o.is_shield=0;o.is_review=1;o.can_review=1}
    function fixAll(){fix(v.programObj);fix(v.programDetail);fix(v.playingProgramObj);
        if(Array.isArray(v.programList))v.programList.forEach(fix);
        if(Array.isArray(v.currentProgramList))v.currentProgramList.forEach(fix);
        if(Array.isArray(v.playingProgramList))v.playingProgramList.forEach(fix);
        if(v.currChannelDetail)v.currChannelDetail.copyright_image='';
        if(v.currChannel)v.currChannel.copyright_image=''}
    fixAll();
    setInterval(fixAll,3000);
    v.isCopyright=false;
    var m=document.querySelector('.image-mask');if(m)m.style.display='none';
    v.$forceUpdate();

    // ===== 2. Token 自举（v0.18） =====
    // 服务端已清空 ch10 live_address，无法再从直播播放器获取 token。
    // 改为：找一个官方回放节目（is_review=1）的 shift_address，RSA 解密出 token。
    var PUB='-----BEGIN PUBLIC KEY-----\nMIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQDP5hzPUW5RFeE2xBT1ERB3hHZI\nVotn/qatWhgc1eZof09qKjElFN6Nma461ZAwGpX4aezKP8Adh4WJj4u2O54xCXDt\nwzKRqZO2oNZkuNmF2Va8kLgiEQAAcxYc8JgTN+uQQNpsep4n/o1sArTJooZIF17E\ntSqSgXDcJ7yDj5rc7wIDAQAB\n-----END PUBLIC KEY-----';
    var SECRET='28c8edde3d61a0411511d3b1866f0636';
    // v0.34: 动态跟随页面 bundle 版本（v0.25 硬编码、2026-12 页面升到 v2.48.1 后再次全灭——
    // CDN 按 JWT 的 version 盖章拦截，盖章来自请求头 version；服务端按 uuid+流名缓存
    // 新铸 token 约 30s，旧版本请求会污染该窗口）。从脚本 URL 里解析 vX.Y.Z。
    var VER=(function(){try{var ss=document.scripts;for(var i=0;i<ss.length;i++){var m=(ss[i].src||'').match(/\.v(\d+\.\d+\.\d+)\.js(?:\?|$)/);if(m)return m[1]}}catch(e){}return '2.48.1'})();
    var _tok=null;
    function md5(s){ // 精简 MD5（与服务端签名算法一致）
        function rl(n,c){return(n<<c)|(n>>>(32-c))}
        function add(x,y){var l=(x&0xffff)+(y&0xffff),m=(x>>16)+(y>>16)+(l>>16);return(m<<16)|(l&0xffff)}
        function cmn(q,a,b,x,s,t){a=add(add(a,q),add(x,t));return add(rl(a,s),b)}
        function ff(a,b,c,d,x,s,t){return cmn((b&c)|((~b)&d),a,b,x,s,t)}
        function gg(a,b,c,d,x,s,t){return cmn((b&d)|(c&(~d)),a,b,x,s,t)}
        function hh(a,b,c,d,x,s,t){return cmn(b^c^d,a,b,x,s,t)}
        function ii(a,b,c,d,x,s,t){return cmn(c^(b|(~d)),a,b,x,s,t)}
        function bl(s){var b=[],m=255;for(var i=0;i<s.length*8;i+=8)b[i>>5]|=(s.charCodeAt(i/8)&m)<<(i%32);return b}
        function hx(b){var h='0123456789abcdef',s='';for(var i=0;i<b.length*4;i++)s+=h.charAt((b[i>>2]>>((i%4)*8+4))&0xf)+h.charAt((b[i>>2]>>((i%4)*8))&0xf);return s}
        s=unescape(encodeURIComponent(s));var x=bl(s);
        x[s.length>>2]|=0x80<<((s.length%4)<<3);x[(((s.length+8)>>6)<<4)+14]=s.length*8;
        var a=1732584193,b=-271733879,c=-1732584194,d=271733878;
        for(var i=0;i<x.length;i+=16){var oa=a,ob=b,oc=c,od=d;
            a=ff(a,b,c,d,x[i],7,-680876936);d=ff(d,a,b,c,x[i+1],12,-389564586);c=ff(c,d,a,b,x[i+2],17,606105819);b=ff(b,c,d,a,x[i+3],22,-1044525330);
            a=ff(a,b,c,d,x[i+4],7,-176418897);d=ff(d,a,b,c,x[i+5],12,1200080426);c=ff(c,d,a,b,x[i+6],17,-1473231341);b=ff(b,c,d,a,x[i+7],22,-45705983);
            a=ff(a,b,c,d,x[i+8],7,1770035416);d=ff(d,a,b,c,x[i+9],12,-1958414417);c=ff(c,d,a,b,x[i+10],17,-42063);b=ff(b,c,d,a,x[i+11],22,-1990404162);
            a=ff(a,b,c,d,x[i+12],7,1804603682);d=ff(d,a,b,c,x[i+13],12,-40341101);c=ff(c,d,a,b,x[i+14],17,-1502002290);b=ff(b,c,d,a,x[i+15],22,1236535329);
            a=gg(a,b,c,d,x[i+1],5,-165796510);d=gg(d,a,b,c,x[i+6],9,-1069501632);c=gg(c,d,a,b,x[i+11],14,643717713);b=gg(b,c,d,a,x[i],20,-373897302);
            a=gg(a,b,c,d,x[i+5],5,-701558691);d=gg(d,a,b,c,x[i+10],9,38016083);c=gg(c,d,a,b,x[i+15],14,-660478335);b=gg(b,c,d,a,x[i+4],20,-405537848);
            a=gg(a,b,c,d,x[i+9],5,568446438);d=gg(d,a,b,c,x[i+14],9,-1019803690);c=gg(c,d,a,b,x[i+3],14,-187363961);b=gg(b,c,d,a,x[i+8],20,1163531501);
            a=gg(a,b,c,d,x[i+13],5,-1444681467);d=gg(d,a,b,c,x[i+2],9,-51403784);c=gg(c,d,a,b,x[i+7],14,1735328473);b=gg(b,c,d,a,x[i+12],20,-1926607734);
            a=hh(a,b,c,d,x[i+5],4,-378558);d=hh(d,a,b,c,x[i+8],11,-2022574463);c=hh(c,d,a,b,x[i+11],16,1839030562);b=hh(b,c,d,a,x[i+14],23,-35309556);
            a=hh(a,b,c,d,x[i+1],4,-1530992060);d=hh(d,a,b,c,x[i+4],11,1272893353);c=hh(c,d,a,b,x[i+7],16,-155497632);b=hh(b,c,d,a,x[i+10],23,-1094730640);
            a=hh(a,b,c,d,x[i+13],4,681279174);d=hh(d,a,b,c,x[i],11,-358537222);c=hh(c,d,a,b,x[i+3],16,-722521979);b=hh(b,c,d,a,x[i+6],23,76029189);
            a=hh(a,b,c,d,x[i+9],4,-640364487);d=hh(d,a,b,c,x[i+12],11,-421815835);c=hh(c,d,a,b,x[i+15],16,530742520);b=hh(b,c,d,a,x[i+2],23,-995338651);
            a=ii(a,b,c,d,x[i],6,-198630844);d=ii(d,a,b,c,x[i+7],10,1126891415);c=ii(c,d,a,b,x[i+14],15,-1416354905);b=ii(b,c,d,a,x[i+5],21,-57434055);
            a=ii(a,b,c,d,x[i+12],6,1700485571);d=ii(d,a,b,c,x[i+3],10,-1894986606);c=ii(c,d,a,b,x[i+10],15,-1051523);b=ii(b,c,d,a,x[i+1],21,-2054922799);
            a=ii(a,b,c,d,x[i+8],6,1873313359);d=ii(d,a,b,c,x[i+15],10,-30611744);c=ii(c,d,a,b,x[i+6],15,-1560198380);b=ii(b,c,d,a,x[i+13],21,1309151649);
            a=ii(a,b,c,d,x[i+4],6,-145523070);d=ii(d,a,b,c,x[i+11],10,-1120210379);c=ii(c,d,a,b,x[i+2],15,718787259);b=ii(b,c,d,a,x[i+9],21,-343485551);
            a=add(a,oa);b=add(b,ob);c=add(c,oc);d=add(d,od)}
        return hx([a,b,c,d])}
    function rsaDec(enc){
        var hex=window.atob(enc).split('').map(function(ch){return('0'+ch.charCodeAt(0).toString(16)).slice(-2)}).join('').toUpperCase();
        var cr=new JSEncrypt();cr.setPublicKey(PUB);var out='';
        for(var p=0;p<hex.length;){var ch=hex.slice(p,p+256);p+=256;
            var by=(ch.replace(/\r|\n/g,'').match(/[\da-fA-F]{2}/g)||[]).map(function(h){return parseInt(h,16)});
            var b64=window.btoa(String.fromCharCode.apply(String,by));if(!b64)continue;
            var mm=cr.decrypt(b64);if(mm)out+=mm}
        return out}
    function signP(ps){var n={platform:'pc',version:VER,nonce:Math.random().toString(36).slice(-8),timestamp:Math.floor(Date.now()/1000),'Api-Version':'v1'};
        var e={},k;for(k in ps)e[k]=ps[k];for(k in n)e[k]=n[k];
        var ks=Object.keys(e).sort(),s='';for(var i=0;i<ks.length;i++)if(e[ks[i]]!=null)s+=ks[i]+'='+e[ks[i]]+'&';
        e.sign=md5(md5(s+SECRET));return e}
    function apiGet(path,ps,rt){var sg=signP(ps||{});ps=ps||{};
        var q=Object.keys(ps).map(function(k){return encodeURIComponent(k)+'='+encodeURIComponent(ps[k])}).join('&');
        var hd={'Accept':'application/json, text/plain, */*'},k;
        for(k in sg)hd[k]=sg[k];hd['M-Uuid']=localStorage.getItem('uuid')||'';
        if(rt===undefined)rt=1;
        return fetch('https://kapi.kankanews.com'+path+(q?'?'+q:''),{headers:hd}).then(function(r){return r.json()}).catch(function(e){
            if(rt>0){console.warn('[SMGTV] [API] 请求失败，重试一次:',path);return apiGet(path,ps,rt-1)}
            throw e})}
    function tokFromUrl(url){try{var u=new URL(url),t=u.searchParams.get('token');if(!t)return null;
        var mt=u.pathname.match(/\/live\/([^/]+)\//);if(!mt)return null;
        var pl=JSON.parse(atob(t.split('.')[1]));
        return{token:t,volcSecret:u.searchParams.get('volcSecret'),volcTime:u.searchParams.get('volcTime'),stream:mt[1],exp:pl.exp||0,ver:pl.version||''}}catch(e){return null}}
    var REFRESH_MARGIN=120*1000; // v0.19: token TTL 已缩短（实测 6 分钟），提前 2 分钟刷新
    // v0.21-fix: CDN 实际校验的是 volcTime（iat+600s，10分钟），不是 JWT exp（12小时）。
    // Playwright 2026-09-12 实测：旧 token exp 还剩 11.8h 但 volcTime 已过期 -189s → manifest 403；
    // 新 token volcTime 剩 601s → 200。有效期取两者最小值。
    function tokLeft(t){if(!t||!t.exp)return 0;var e=t.exp*1000-Date.now();var v=t.volcTime?(Number(t.volcTime)*1000-Date.now()):e;return Math.min(e,v)}
    function tokValid(t){return!!t&&!!t.token&&(tokLeft(t)>REFRESH_MARGIN)&&(!t.ver||t.ver===VER)} // v0.34: 盖章版本不对的 token exp 再久也会被 CDN 403
    function findDonor(){var ls=[v.programList,v.currentProgramList,v.playingProgramList];
        for(var i=0;i<ls.length;i++){if(!Array.isArray(ls[i]))continue;
            for(var j=0;j<ls[i].length;j++)if(ls[i][j]&&ls[i][j].is_review===1&&ls[i][j].id)return ls[i][j].id}
        return 2215494}
    var DONOR_IDS=[2215494,2215102,2213967],SCAN_DAYS=7,SCAN_OFF=0;
    function dStr(off){var d=new Date(Date.now()-off*86400000);
        return d.getFullYear()+'-'+('0'+(d.getMonth()+1)).slice(-2)+'-'+('0'+d.getDate()).slice(-2)}
    var _tokPending=null; // v0.20: 并发 guard，多次 initPlayer 共用一次自举
    function ensureTok(cb){
        if(tokValid(_tok)){cb(_tok);return}
        if(_tokPending){_tokPending.push(cb);return}
        _tokPending=[cb];
        function done(t){var c=_tokPending;_tokPending=null;for(var i=0;i<c.length;i++){try{c[i](t)}catch(e){}}}
        var tried={},q=[],scanOff=1,t0=Date.now(),verRet=0; // v0.20: 从昨天开始扫；30s 超时；v0.34: verRet=版本盖章不匹配重试次数
        function en(id){if(id&&!tried[id]&&q.indexOf(id)===-1)q.push(id)}
        en((v.playingProgramObj&&v.playingProgramObj.id)||(v.programObj&&v.programObj.id)); // v0.34: 当前节目 detail 的 live_address（非版权时）是现成的新版本 token 源
        en(findDonor());for(var i=0;i<DONOR_IDS.length;i++)en(DONOR_IDS[i]);
        function scan(off,done){
            if(off>SCAN_DAYS){done();return}
            var ds=dStr(off);
            console.log('[SMGTV] [Token] 回翻节目单找 donor:',ds);
            apiGet('/content/pc/tv/programs',{channel_id:10,date:ds}).then(function(d){
                var ls=(d&&d.result&&d.result.programs)||[],n=0;
                for(var j=0;j<ls.length;j++)if(ls[j]&&ls[j].is_review===1&&ls[j].id&&!tried[ls[j].id]&&q.indexOf(ls[j].id)===-1){q.push(ls[j].id);n++}
                console.log('[SMGTV] [Token] '+ds+': +'+n+' donors');done()}).catch(function(e){console.warn('[SMGTV] [Token] 回翻失败 '+ds);done()})}
        (function next(){
            if(Date.now()-t0>30000){console.error('[SMGTV] [Token] 自举超时(30s)');done(null);return}
            if(!q.length){
                scan(scanOff++,function(){
                    if(!q.length&&scanOff>SCAN_DAYS){console.error('[SMGTV] [Token] 所有 donor 均无地址');done(null);return}
                    next()});
                return}
            var did=q.shift();
            if(tried[did]){next();return}
            tried[did]=true;
            console.log('[SMGTV] [Token] 获取 donor 节目:',did);
            apiGet('/content/pc/tv/program/detail',{channel_program_id:did}).then(function(d){
                var r=(d&&d.result)||{},enc=r.channel_info&&r.channel_info.shift_address;
                if(!enc&&r.channel_info&&r.channel_info.live_address)enc=r.channel_info.live_address;
                if(!enc){console.warn('[SMGTV] [Token] donor 无地址，换下一个 (id='+did+')');next();return}
                var pl=rsaDec(enc);if(!pl)throw new Error('解密失败');
                var t=tokFromUrl(pl);if(!t)throw new Error('URL 解析失败');
                // v0.34: 盖章版本与页面不一致的 token 会被 CDN 403（两种 URL 形态都拒）；
                // 服务端按 uuid+流名缓存新铸 token 约 30s，等缓存过期后重问同一 donor 即可拿到新盖章
                if(t.ver&&t.ver!==VER){
                    if(verRet<3){verRet++;console.warn('[SMGTV] [Token] token 版本 '+t.ver+' != 页面 '+VER+'，等 32s 缓存过期后重试 donor '+did);
                        setTimeout(function(){delete tried[did];q.unshift(did);t0=Date.now();next()},32000);return}
                    console.warn('[SMGTV] [Token] 版本仍不对，换下一个 donor');next();return}
                _tok=t;if(DONOR_IDS[0]!==did)DONOR_IDS.unshift(did);
                console.log('[SMGTV] [Token] 就绪, donor='+did+', stream='+t.stream);
                done(t)}).catch(function(e){console.warn('[SMGTV] [Token] donor 出错，换下一个:',e&&e.message);next()})})()}

    // ===== 3. 构建 URL =====
    // v0.33: 直播用裸 URL（服务端原生滑动窗口 #EXT-X-VERSION:3，5 段，seq 实时推进）。
    // 带 startTime 会变成 #EXT-X-VERSION:6 时移形态，每次只给固定 30 秒——播 30 秒就停，
    // 就是用户看到的“转圈/卡住”。实测同一 token：裸 URL seq 每 10 秒 +1；startTime 永远不变。
    var _liveShiftMode=false;
    function makeShift(ts){
        if(!tokValid(_tok)){console.error('[SMGTV] token 未就绪，请稍后重试');return null}
        return 'https://volc-stream.kksmg.com/live/'+_tok.stream
            +'/index.m3u8?token='+_tok.token
            +'&volcSecret='+_tok.volcSecret
            +'&volcTime='+_tok.volcTime
            +'&startTime='+ts;
    }
    function makeLiveShift(){
        if(!tokValid(_tok)){console.error('[SMGTV] token 未就绪，请稍后重试');return null}
        return 'https://volc-stream.kksmg.com/live/'+_tok.stream
            +'/index.m3u8?token='+_tok.token
            +'&volcSecret='+_tok.volcSecret
            +'&volcTime='+_tok.volcTime
            +'&startTime='+(Math.floor(Date.now()/1000)-30);
    }
    function makeLive(){
        if(_liveShiftMode)return makeLiveShift();   // 裸 URL 被 403 时的兜底
        if(!tokValid(_tok)){console.error('[SMGTV] token 未就绪，请稍后重试');return null}
        return 'https://volc-stream.kksmg.com/live/'+_tok.stream
            +'/index.m3u8?token='+_tok.token
            +'&volcSecret='+_tok.volcSecret
            +'&volcTime='+_tok.volcTime;
    }
    window.makeShift=makeShift;window.makeLive=makeLive;
    // 预取 token（页面加载后即开始，TTL 短，靠看门狗续期）
    ensureTok(function(t){if(t)console.log('[SMGTV] ✅ token 已就绪，可点击节目播放')});
    // v0.19: 直播看门狗 — token 快过期则刷新并切源；media error 4 则重建恢复
    // v0.21: 加 manifest 403 计数。新 token 也可能 403（IP 漂移），此时 HLS 会用同一死 URL 无限重试，
    // 而 video.error 为空、旧看门狗看不到。累计 3 次 403 即强制刷新 token。
    var _wdTmr=null,_m403=0,_m403Tmr=null,M403_LIMIT=1,_last403Tok=''; // v0.34: 上次 403 的 token，换新 token 后仍被拒才切时移模式
    function stopWd(){if(_wdTmr){clearInterval(_wdTmr);_wdTmr=null}if(_monTmr){clearInterval(_monTmr);_monTmr=null}}
    // v0.28: 秒级监控。每秒一行：paused/currentTime增量/readyState/缓冲/error/token剩余/403计数。
    // 30秒看门狗只看快照，定位转圈必须看逐秒。
    var _monTmr=null,_lastCt=null;
    function startMon(tag,pl){
        if(_monTmr)clearInterval(_monTmr);_lastCt=null;
        _monTmr=setInterval(function(){
            try{
                if(!v.player||v.player!==pl){clearInterval(_monTmr);_monTmr=null;return}
                var vd=pl.video,ct=vd?vd.currentTime:-1,dCt=(_lastCt===null)?0:(ct-_lastCt);_lastCt=ct;
                var be=-1;try{if(vd&&vd.buffered&&vd.buffered.length)be=vd.buffered.end(vd.buffered.length-1)}catch(e){}
                var err=(vd&&vd.error)?(vd.error.code+'/'+(vd.error.message||'').slice(0,40)):'-';
                console.log('[SMGTV] [Mon]['+tag+'] paused='+(vd?vd.paused:'?')+' ct='+(typeof ct==='number'?ct.toFixed(1):ct)+' dCt='+dCt.toFixed(1)+' rs='+(vd?vd.readyState:'?')+' buf='+(typeof be==='number'?be.toFixed(1):be)+' err='+err+' tokLeft='+Math.max(0,Math.round(tokLeft(_tok)/1000))+'s m403='+_m403);
            }catch(e){}
        },1000);
        console.log('[SMGTV] [Mon] 秒级监控已启动 ('+tag+')')}
    // v0.22: xgplayer 包装了 HLS 错误，真实 HTTP 状态在 err.ext.httpCode（实测 errorCode 2100/errorType network）
    function is403(err){try{if(!err)return false;if(err.ext&&err.ext.httpCode===403)return true;
        if(err.code===403)return true;if(err.response&&err.response.code===403)return true;
        var m=''+(err.message||err.errorMessage||err||'');return m.indexOf('403')!==-1}catch(e){return false}}
    function note403(){_m403++;if(_m403Tmr)clearTimeout(_m403Tmr);
        _m403Tmr=setTimeout(function(){_m403=0;_m403Tmr=null},60000)}
    var _stallS=0,_loadFail=0;
    function startWd(){
        stopWd();var fails=0;_m403=0;_stallS=0;_loadFail=0;_last403Tok='';
        _wdTmr=setInterval(function(){
            try{
                var pl=v.player;if(!pl)return;
                slideWin(pl); // v0.31: 每 tick 前移窗口否则 30 秒卡死
                // v0.32: stall 检测。[Mon] 实证卡住时 dCt=0+rs=2+buf满+无错无403——HLS 以为 VOD 播完了。
                try{
                    var _vd=pl.video,_ct=_vd?_vd.currentTime:-1;
                    if(_lastCt!==null&&_vd&&!_vd.error&&!_vd.paused&&_vd.readyState>=2&&_ct===_lastCt){_stallS+=30}
                    else if(_ct!==_lastCt){_stallS=0}
                    if(_stallS>=30&&_vd&&!_vd.error){
                        console.warn('[SMGTV] [Live] STALL（ct 卡在 '+_ct.toFixed(1)+'s）——强制切源刷新窗口');
                        _stallS=0;
                        // v0.33: 优先“只重启轮询”（保住缓冲和进度），轮询活着才真切源。
                        if(rearmPoll(pl)){console.log('[SMGTV] [Live] 卡死恢复：轮询已重启（未重建）');return}
                        console.warn('[SMGTV] [Live] 轮询活着但窗口不前进 — 切源');
                        ensureTok(function(t){
                            if(!t||!v.player||v.player!==pl)return;
                            var url=makeLive();if(!url||typeof pl.switchURL!=='function')return;
                            Promise.resolve(pl.switchURL(url,{seamless:false,currentTime:0})).then(function(){if(pl.paused)try{pl.play()}catch(e){}console.log('[SMGTV] [Live] 卡死恢复切源完成')}).catch(function(e){console.error('[SMGTV] [Live] 卡死恢复失败:',e&&e.message)})});
                        return}
                }catch(e){}
                // v0.34: 初始加载失败（rs=0 黑屏）stall 检测覆盖不到（要求 rs>=2），且 HLS 放弃时无 error——
                // 连续 2 个 tick（60s）ct=0/rs<2/无错就强制重刷 token 并切源
                try{
                    var _lvd=pl.video;
                    if(_lvd&&!_lvd.error&&!_lvd.paused&&_lvd.readyState<2&&_lvd.currentTime===0)_loadFail++;
                    else _loadFail=0;
                    if(_loadFail>=2){_loadFail=0;console.warn('[SMGTV] [Live] 初始加载 60s 内未 ready — 强制重刷 token');
                        _tok=null;
                        ensureTok(function(t){if(!t||!v.player||v.player!==pl)return;var url=makeLive();if(!url||typeof pl.switchURL!=='function')return;Promise.resolve(pl.switchURL(url,{seamless:false,currentTime:0})).then(function(){if(pl.paused)try{pl.play()}catch(e){}console.log('[SMGTV] [Live] 加载失败恢复切源完成')}).catch(function(e){console.error('[SMGTV] [Live] 加载失败恢复失败:',e&&e.message)})});
                        return}
                }catch(e){}
                var needRef=tokLeft(_tok)<REFRESH_MARGIN;
                if(_m403>=M403_LIMIT){
                    console.warn('[SMGTV] [Live] manifest 403 x'+_m403+'，强制刷新 token（token 剩余 '+Math.max(0,Math.round(tokLeft(_tok)/1000))+'s，多半是 IP 漂移）');
                    // v0.34: 盖章版本不对的 token 两种形态都会 403，先刷 token（donor 已校验版本）；
                    // 换新 token 后裸 playlist 仍被拒，才永久切时移模式（v0.33 兜底保留）
                    if(!_liveShiftMode&&_tok){
                        if(_last403Tok&&_tok.token!==_last403Tok){_liveShiftMode=true;console.warn('[SMGTV] [Live] 换新 token 后裸 playlist 仍被拒 — 直播改用时移模式')}
                        else _last403Tok=_tok.token}
                    needRef=true;_m403=0}
                if(needRef){
                    console.log('[SMGTV] [Live] token 将过期，刷新中…');
                    _tok=null;
                    ensureTok(function(t){
                        if(!t||!v.player||v.player!==pl)return;
                        var url=makeLive();if(!url||typeof pl.switchURL!=='function')return;
                        Promise.resolve(pl.switchURL(url,{seamless:false,currentTime:0})).then(function(){
                            fails=0;_m403=0;if(pl.paused)try{pl.play()}catch(e){}
                            console.log('[SMGTV] [Live] token 已刷新')}).catch(function(e){console.error('[SMGTV] [Live] 刷新失败:',e&&e.message)})});
                    return}
                // v0.27: error 4 是解码/remux 失败，不是 token 问题，刷 token 修不好还浪费 token。
                // 改为重建播放器让 transmux 重来。
                var vd=pl.video;
                if(vd&&vd.error&&vd.error.code===4&&fails<2){
                    fails++;console.warn('[SMGTV] [Live] 媒体错误 4，重建播放器 ('+fails+'/2，token 保留)');
                    try{if(v.player===pl){v.destroyPlayer();v.player=null}}catch(e){}
                    try{v.initPlayer()}catch(e){console.error('[SMGTV] [Live] 重建失败:',e&&e.message)}}
                else if(vd&&!vd.error){fails=0}
            }catch(e){}
        },30000);
        console.log('[SMGTV] [Live] 看门狗已启动')}
    // ===== v0.33 根因修复：HLS 把直播轮询 URL 冻住了 =====
    // 实测（Playwright 注入 HLS 实例，build 3.0.20）：
    //   _refreshM3U8(): var o = currentStream.url;  // 只取一次字符串
    //                   _manifestLoader.load(o).then(function(){ if(isLive) _pollM3U8(o,...) })
    //   poll(url,...,10s): f(){ load(url).then(v=>{ if(!v[0]) return; onOk(); _timer=setTimeout(f,10s) }) }
    // CDN 对固定 startTime 永远返回同样 3 个 10s 分片（MEDIA-SEQUENCE 不前进），
    // 而那个 url 字符串被闭包冻结 → 每轮拉回同样的分片 → 播完 30 秒就没新数据，
    // 画面卡在 29.9~32.0s，rs=2、缓冲满、无 error、无 403（[Mon] 的 dCt=0 签名）。
    // 实测：40 秒内 3 次轮询 startTime 全是 1792723656；改 config.url/currentStream.url 无效。
    // 唯一每轮都跑的是 loader.load，所以必须在这里逐次重写 startTime。
    var _lastLiveStart=0;
    // v0.21: 直播 manifest 403 计数器。v0.31: 改常驻——switchURL 会重建整个 HLS 实例，
    // 一次性 hook 会丢。每 2 秒检查当前 loader，没挂就挂上。
    function hookLive403(pl){
        function doHook(){
            try{
                var hls=pl.plugins&&pl.plugins.hls&&pl.plugins.hls.hls;
                if(!hls||!hls._manifestLoader)return false;
                var ml=hls._manifestLoader;
                if(ml._smg403Hooked)return true;ml._smg403Hooked=true;
                var ol=ml.load.bind(ml);
                ml.load=function(url){
                    var a=[].slice.call(arguments);
                    // v0.33: 每次 load（含每 10 秒轮询）都把窗口前移，单调递增
                    try{
                        if(typeof a[0]==='string'&&a[0].indexOf('startTime=')!==-1){
                            var fresh=Math.floor(Date.now()/1000)-30;
                            if(fresh<=_lastLiveStart)fresh=_lastLiveStart+1;
                            _lastLiveStart=fresh;
                            a[0]=a[0].replace(/startTime=\d+/,'startTime='+fresh)}
                    }catch(e){}
                    var p;try{p=ol.apply(this,a)}catch(e){throw e}
                    if(p&&typeof p.catch==='function')p.catch(function(err){
                        if(is403(err)){note403();console.warn('[SMGTV] [Live] manifest 403 ('+_m403+'/'+M403_LIMIT+')')}});
                    return p};
                console.log('[SMGTV] [Live] loader 已挂载（startTime 重写 + 403 计数）');
                return true;
            }catch(e){return false}}
        doHook();
        setInterval(function(){try{if(v.player)doHook()}catch(e){}},2000)}
    // v0.33: poll() 在拿到空播放列表时 `if(!v[0]) return` 直接停表，不再续轮。
    // 检测到定时器已死就用新 URL 重新起轮，避免直接重建播放器。
    function rearmPoll(pl){
        try{
            var hls=pl&&pl.plugins&&pl.plugins.hls&&pl.plugins.hls.hls;
            if(!hls||!hls._playlist)return false;
            var ml=hls._manifestLoader;
            if(ml&&ml._timer)return false;
            if(typeof hls._pollM3U8!=='function')return false;
            var cs=hls._playlist.currentStream;
            var u=(cs&&cs.url)||(hls.config&&hls.config.url)||(pl.config&&pl.config.url);
            if(!u)return false;
            console.log('[SMGTV] [Live] 轮询定时器已停，重新启动轮询');
            hls._pollM3U8(u,null,null);
            return true;
        }catch(e){return false}}
    // v0.31: 每 30 秒把 HLS 内部存的 manifest URL 前移到 startTime=now-30（v0.33 起仅作冗余）。
    // CDN 的 VERSION:6 回放形态只给固定 30 秒，不前移就卡死（[Mon] 实证 dCt=0）。
    function slideWin(pl){
        try{
            if(!pl)return false;
            var hls=pl.plugins&&pl.plugins.hls&&pl.plugins.hls.hls;
            if(!hls)return false;
            var fresh=Math.floor(Date.now()/1000)-30,chg=false;
            function rw(o,k){try{if(o&&typeof o[k]==='string'&&o[k].indexOf('startTime=')!==-1){var n=o[k].replace(/startTime=\d+/,'startTime='+fresh);if(n!==o[k]){o[k]=n;chg=true}}}catch(e){}}
            rw(hls.config,'url');
            if(hls._playlist&&hls._playlist.currentStream)rw(hls._playlist.currentStream,'url');
            rw(pl.config,'url');
            if(chg)console.log('[SMGTV] [Live] window slid → ts='+fresh);
            return chg;
        }catch(e){return false}}
    // v0.22: 回看看门狗 — 回看节目通常 40-90 分钟，但 token volcTime 仅 10 分钟，
    // 不刷新会在中途 403 → 黑屏。这里刷新 token 并在当前节目位置重新切源。
    function startReplayWd(getPos){
        stopWd();_m403=0;var e4fails=0;
        _wdTmr=setInterval(function(){
            try{
                var pl=v.player;if(!pl)return;
                // v0.27: error 4 是解码问题，重建播放器，不刷 token。
                var vd0=pl.video;
                if(vd0&&vd0.error&&vd0.error.code===4){
                    if(e4fails<2){e4fails++;console.warn('[SMGTV] [回看] 媒体错误 4，重建播放器 ('+e4fails+'/2)');
                        try{if(v.player===pl){v.destroyPlayer();v.player=null}}catch(e){}
                        try{v.initPlayer()}catch(e){}}
                    return}
                else if(vd0&&!vd0.error){e4fails=0}
                var left=tokLeft(_tok);
                var needRef=left<REFRESH_MARGIN;
                if(_m403>=M403_LIMIT){console.warn('[SMGTV] [回看] manifest 403 x'+_m403+'，强制刷新 token');needRef=true;_m403=0}
                if(!needRef)return;
                console.log('[SMGTV] [回看] token 将过期，刷新中…');
                _tok=null;
                ensureTok(function(t){
                    if(!t||!v.player||v.player!==pl)return;
                    var at=getPos&&getPos();if(!at)return;
                    var url=makeShift(Math.floor(at.start+at.pos));
                    if(!url||typeof pl.switchURL!=='function')return;
                    console.log('[SMGTV] [回看] 在 pos='+Math.round(at.pos)+'s 处重新切源');
                    Promise.resolve(pl.switchURL(url,{seamless:false,currentTime:0})).then(function(){
                        _m403=0;if(pl.paused)try{pl.play()}catch(e){}
                        console.log('[SMGTV] [回看] token 已刷新')}).catch(function(e){console.error('[SMGTV] [回看] 刷新失败:',e&&e.message)})});
            }catch(e){}
        },30000);
        console.log('[SMGTV] [回看] 看门狗已启动')}

    // ===== 4. 拦截 initPlayer（v0.19: 直播用裸 manifest + 看门狗，回放走节目起点） =====
    // v0.26: in-flight 幂等。页面一切节目连发 2-3 个 tv/* 请求，每个都调 initPlayer，
    // 而 token 自举是异步的 → 旧版会建 3 个播放器互相撕扯 = 有画面但一直转圈。
    var _initKey=null;
    var origInit=v.initPlayer;
    v.initPlayer=function(){
        var p=v.programObj;
        if(p&&p.start_time){
            var self=this,args=arguments;
            var key=p.id+':'+p.start_time;
            if(_initKey&&_initKey===key){console.log('[SMGTV] initPlayer 重复调用已跳过:',key);return}
            _initKey=key;
            var isLive0=p.play!==0;
            ensureTok(function(t){
                if(!t){_initKey=null;console.error('[SMGTV] 无 token，回退原 initPlayer');return origInit.apply(self,args)}
                if(_initKey!==key){console.log('[SMGTV] 已被更新的 initPlayer 取代，放弃构建:',key);return}
                var url=isLive0?makeLive():makeShift(p.start_time);
                if(!url){_initKey=null;console.error('[SMGTV] URL 构建失败');return}
                try{
                var isLive=p.play!==0;
                var pStart=isLive?Math.floor(Date.now()/1000):p.start_time;
                var pEnd=isLive?(pStart+3600):(p.end_time||(pStart+7200));
                console.log('[SMGTV] ['+(isLive?'直播':'回放')+'] 正在播放:',p.name,'时间戳:',pStart);
                v.destroyPlayer();
                var vol=Number(localStorage.getItem('playerVolume'))||0.5;
                v.player=new v.$xgplayer({
                    el:v.$refs.livePlayer,
                    url:url,
                    isLive:isLive,
                    fluid:true,
                    crossOrigin:true,
                    controls:true,
                    volume:vol,
                    playbackRate:[2,1.5,1.25,1,.75,.5],
                    ignores:['cssFullscreen'],
                    keyShortcut:true,
                    lang:'zh-cn',
                    closeVideoClick:true,
                    plugins:[v.$hlsPlayer]
                });
                v.player.muted=v.isMuted;

                // --- 回放 Hook: 虚拟位置追踪 + 动态 startTime 防30秒冻结（仅回放，直播边缘为原生滑动窗口） ---
                if(!isLive)(function hookML(){
                    var n=0;var t=setInterval(function(){
                        n++;var hls=v.player.plugins&&v.player.plugins.hls&&v.player.plugins.hls.hls;
                        if(!hls||!hls._manifestLoader){if(n>20)clearInterval(t);return}
                        clearInterval(t);
                        var ml=hls._manifestLoader;var ol=ml.load.bind(ml);

                        // 虚拟位置追踪: 不依赖 player.currentTime (HLS.js会重置它)
                        var _vPos=0,_vTs=Date.now(),_seeking=false,_hasSeek=false,_seekGen=0,_seekTmr=null,_seekQueue=Promise.resolve();
                        try{Object.defineProperty(v.player,'offsetCurrentTime',{get:function(){return _vPos},set:function(){},configurable:true,enumerable:true})}catch(e){}
                        function clamp(pos){pos=Number(pos);if(!isFinite(pos))return 0;return Math.max(0,Math.min(pEnd-pStart,pos))}
                        function publish(){v.player.offsetCurrentTime=_vPos}
                        // v0.22: 暴露当前节目位置，供回看看门狗刷新 token 后原位续播
                        v.player._smgReplayPos=function(){return {start:pStart,pos:_vPos}};
                        // 每0.5秒推进虚拟位置 (播放中)
                        setInterval(function(){
                            if(!v.player.paused&&!_seeking){
                                var now=Date.now();_vPos=clamp(_vPos+(now-_vTs)/1000);_vTs=now;publish();
                            }else{_vTs=Date.now()}
                        },500);
                        // 首次寻道前，媒体相对时间可同步到节目时间
                        setInterval(function(){
                            if(!v.player.paused&&!_seeking&&!_hasSeek){
                                _vPos=clamp(v.player.currentTime);_vTs=Date.now();publish();
                            }
                        },1000);
                        publish();

                        // 覆写 player.seek() — 仅用户拖动进度条时触发
                        v.player.seek=function(time){
                            var target=clamp(time),ts=Math.floor(pStart+target),gen=++_seekGen,wasPaused=v.player.paused;
                            _vPos=target;_vTs=Date.now();_seeking=true;_hasSeek=true;publish();
                            if(_seekTmr)clearTimeout(_seekTmr);
                            console.log('[SMGTV] [回放] Seek目标→',ts,'pos:',target.toFixed(1)+'s');
                            _seekTmr=setTimeout(function(){
                                var finalTarget=_vPos,finalTs=Math.floor(pStart+finalTarget),finalGen=_seekGen;
                                _seekQueue=_seekQueue.catch(function(){}).then(function(){
                                    if(finalGen!==_seekGen)return;
                                    var url=makeShift(finalTs);
                                    if(!url||typeof v.player.switchURL!=='function'){
                                        console.error('[SMGTV] [回放] switchURL不可用');_seeking=false;return;
                                    }
                                    console.log('[SMGTV] [回放] 切换目标分片→',finalTs,'pos:',finalTarget.toFixed(1)+'s');
                                    return Promise.resolve(v.player.switchURL(url,{seamless:false,currentTime:0})).then(function(){
                                        if(finalGen!==_seekGen)return;
                                        _seeking=false;_vTs=Date.now();publish();
                                        if(wasPaused)v.player.pause();else v.player.play();
                                        console.log('[SMGTV] [回放] 切源完成，节目位置:',_vPos.toFixed(1)+'s');
                                    }).catch(function(e){
                                        if(finalGen!==_seekGen)return;
                                        _seeking=false;console.error('[SMGTV] [回放] 切源失败:',e);
                                    });
                                });
                            },150);
                        };

                        // manifestLoader.load: 正常轮询仍使用虚拟节目位置
                        // v0.22: 同时统计 403，供回看看门狗在 token 到期时强制刷新
                        ml.load=function(url){
                            var result;
                            if(typeof url==='string'&&url.indexOf('startTime=')!==-1){
                                var ts=Math.floor(pStart+_vPos);
                                url=url.replace(/startTime=\d+/,'startTime='+ts);
                                console.log('[SMGTV] [回放] startTime→',ts,'vPos:',_vPos.toFixed(1)+'s');
                                result=ol(url);
                            }else{
                                result=ol.apply(this,arguments);
                            }
                            if(result&&typeof result.catch==='function')result.catch(function(err){
                                if(is403(err)){note403();console.warn('[SMGTV] [回放] manifest 403 ('+_m403+'/'+M403_LIMIT+')')}});
                            return result;
                        };
                        // 进度条总时长
                        var dur=pEnd-pStart;
                        Object.defineProperty(v.player.video,'duration',{get:function(){return dur},configurable:true});
                        v.player._duration=dur;
                        console.log('[SMGTV] [回放] 时长:',dur+'s ('+(dur/60).toFixed(1)+' min)');
                    },200);
                })();

                v.player.on('canplay',function(){v.isLoading=false;if(!isLive)try{v.player.video.dispatchEvent(new Event('loadedmetadata'))}catch(e){}});
                v.player.on('ended',function(){
                    if(v.programObj.play===0&&v.playNextProgram)v.playNextProgram()
                });
                if(isLive){startWd();hookLive403(v.player)}else{startReplayWd(function(){return v.player&&v.player._smgReplayPos?v.player._smgReplayPos():null})}
                setTimeout(function(){v.player.play()},200);
                startMon(isLive?'live':'replay',v.player);
                _initKey=null;
                return;
                }catch(e){_initKey=null;console.error('[SMGTV] [回放] 失败:',e)}
            });
            return;
        }
        _initKey=null;
        return origInit.apply(this,arguments);
    };

    console.log('[SMGTV] ✅ 已就绪！token 获取中，稍后点击节目即可播放');
    console.log('[SMGTV] 👉 点击左侧节目列表中的历史节目即可回放（v0.19 支持进度条拖动）');
    console.log('[SMGTV] 👉 或在Console输入 makeShift(时间戳) 获取回放URL');
})();
```

### 手动指定时间点

粘贴上面的代码后，可以在 Console 输入：

```js
// 看1小时前的内容
v.destroyPlayer();
v.player=new v.$xgplayer({
    el:v.$refs.livePlayer,
    url:makeShift(Date.now()/1000-3600),
    isLive:false,fluid:true,
    plugins:[v.$hlsPlayer]
});
v.player.play();

// 看30分钟前
// makeShift(Date.now()/1000 - 1800)

// 看6小时前
// makeShift(Date.now()/1000 - 21600)
```

`makeShift(时间戳)` 也会返回完整的回看 URL，可复制到其他播放器使用。

---

## 模式 B：仅直播（精简版，不含回放）

> ⚠️ v0.18 起页面结构变化，原"恢复流地址 + 调原 initPlayer"已失效。
> 仅直播请直接用模式 A（打开页面即自动播当前直播边缘），本模式保留作其他频道备用。

如果只需要看直播，不需要回看，用这段更短的代码：

```js
// SMGTV 仅直播 — Console 版 (v0.18)
(function(){
    var v=document.querySelector('.huikan').__vue__;
    if(!v){console.error('[SMGTV] 未找到Vue组件');return}
    function f(o){if(!o)return;o.is_shield=0;o.is_review=1;o.can_review=1}
    f(v.programObj);f(v.programDetail);f(v.playingProgramObj);
    if(v.currChannelDetail){v.currChannelDetail.copyright_image='';v.currChannelDetail.live_shift=0}
    if(v.currChannel){v.currChannel.copyright_image='';v.currChannel.live_shift=0}
    v.isCopyright=false;
    var m=document.querySelector('.image-mask');if(m)m.style.display='none';
    v.$forceUpdate();
    try{v.initPlayer();}catch(e){}
})();
```
