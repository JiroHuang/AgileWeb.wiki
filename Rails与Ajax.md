# Ajax

Ajax是Asynchronous JavaScript and XML的縮寫，是一種不需要重新整理頁面，透過JavaScript來與伺服器交換資料、更新網頁內容的技術。目的在於改善使用者的操作介面，提昇流暢度。它主要是透過瀏覽器提供的XMLHttpRequestObject來達成，不過因為跨瀏覽器的困難度，大多數人們會選擇使用JavaScript Library來處理Ajax，例如JQuery、YUI等。雖然Ajax的縮寫中包括XML，但是實務上並不一定要用XML格式，事實上也已經很少人使用XML當作傳輸的格式了。總歸來說，依照Ajax使用的格式分類，有三種方式：

    向伺服器請求 HTML 片段，然後客戶端瀏覽器上的 JavaScript 再替換掉頁面上的元素
    向伺服器請求 JavaScript 程式腳本，然後客戶端瀏覽器執行它
    向伺服器請求 JSON 或 XML 資料格式，然後客戶端瀏覽器的 JavaScript 解析後再動作。

第一種方式非常簡單，但是限制是一次只能更新一小塊內容。Rails 比較常見使用第二種方式，容易使用彈性又大。而第三種方式則將 JavaScript 程式都放在客戶端瀏覽器上，相較於第二種則多了解析 JSON 或 XML 的部份。以Web API的設計角度來看，與表現層無關的JSON格式是比較乾淨的，可以獲得比較好的重複使用性。

講解JavaScript和JQuery語法已經超過本書範圍，本章接下來會假設讀者已經有基本認識。身為一個Web程式設計師，不得不對JavaScript要有基本了解。
Unobtrusive JavaScript

Rails 從 3.0 開始將支援Ajax的JavaScript都改成用Unobtrusive JavaScript(UJS)的方式。什麼是Unobtrusive呢? 用個範例來說吧：

link_to 'Remove', event_path(1), :method => :delete

在Rails 3之前，會輸出：

<a onclick="var f = document.createElement('form'); f.style.display = 'none'; this.parentNode.appendChild(f); f.method = 'POST'; f.action = this.href;var m = document.createElement('input'); m.setAttribute('type', 'hidden'); m.setAttribute('name', '_method'); m.setAttribute('value', 'delete'); f.appendChild(m);f.submit();return false;" href="/events/1">Remove</a>

在Rails 3之後，會輸出：

<a rel="nofollow" data-method="delete" class="delete" href="/events/1">Remove</a>

Unobtrusive也就是將JavaScript程式與HTML完全分開了。
## 第一種方式：替換 HTML 片段

編輯 app/views/events/index.html.erb 最下方加入：

<%= link_to "say hello", { :controller => "welcome", :action => "say" }, :id => "ajax-load"  %>
<div id="content">
</div>

<script type="text/javascript" charset="utf-8">
    $(document).ready(function() {
        
        $('#ajax-load').click( function(){
            $('#content').load( $(this).attr("href") );
            return false;
        });
        
    });
</script>

## 第二種方式：使用 JavaScript 腳本

編輯 app/views/events/index.html.erb，在迴圈中間加入

<%= link_to 'ajax show', event_path(event), :remote => true, "data-type" => "script" %>

編輯 app/controllers/events_controller.rb，在 show action 中加入

respond_to do |format|
  format.html
  format.js
end	

新增 app/views/events/_event.html.erb，內容與 show.html.erb 相同

新增 app/views/events/show.js.erb，內容如下

$('#content').html("<%= escape_javascript(render :partial => 'event') %>")
             .css({ backgroundColor: '#ffff99' });

瀏覽 http://localhost:3000/events

escape_javascript()可以縮寫為j()。

    j()是Rails 3.1之後版本才有

## 第三種方式：使用 JSON 資料格式

JavaScript Object Notation(JSON)是一種源自JavaScript的資料格式，是目前Web應用程式之間的準標準資料交換格式，在Rails之中，每個物件都有to_json方法可以很方便的轉換資料格式。 (TODO)

<%= link_to 'ajax show', event_path(event), :remote => true, "data-type" => :json, :id => "update_foobar" %>

點擊ajax show就會送出Ajax request了，但接下來要怎麼撰寫處理JSON的程式呢?

$(function() {
    $('#update_foobar').bind("ajax:success", function(event, data) {            
        var foobar = $('#foobar');
        foobar.html( data.foobar_number );
    });
});

當然，你也可以把HTML片段當做JSON的資料來傳遞。

另一種JSON的變形是JSONP(JSON with Padding)，將JSON資料包在一個JavaScript function裡，這個做的用處是讓這個API可以跨網域被呼叫。要回傳JSONP格式，只需要在render :json時多一個參數是:callback即可

respond_to do |format|
  format.json { render :json => @user.to_json, :callback => "process_user" }
end

    或是使用Rack::JSONP這個Middleware，只要有?callback=參數就會自動變成JSONP。等同於上述使用:callback => params[:callback]。

Ajax 表單

除了超連結 link_to 加上 :remote 可以變成 Ajax 之外，表單 form_for 也可以加上 :remote 變成 Ajax。

form_for(@user, :remote => true

Ajax 按鈕

同理於超連結 link_to，按鈕 button_to 加上 :remote => true 參數也會變成 Ajax。
關於除錯
使用 Ajax 後，因為頁面沒有經過重新整理，發送的 request 請後是在背景執行的，所以在除錯的時候需要有額外的工具來協助我們觀察 JavaScript 運作的情形。推薦您安裝Firefox 瀏覽器以及 Firebug 這套工具。在Safari或Chrome也有內建類似Firebug的開發工