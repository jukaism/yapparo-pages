<template>
  <div class="infinity-container" :class="{ danger }" @pointerup="offDrag()">
    <v-dialog v-model="infoDialog" width="500">
      <v-card v-if="!!information">
        <v-card-title v-if="!!information.title" class="text-h5 grey lighten-2">
          {{ information.title }}
        </v-card-title>
        <v-card-text>
          <br />
          <div v-html="information.content"></div>
        </v-card-text>
        <v-divider></v-divider>
        <v-card-actions class="justify-center">
          <v-btn
            v-for="(action, aindex) in information.actions"
            :key="'actionKey' + aindex"
            :color="action.color"
            @click="
              action.action()
              nextInformation()
            "
          >
            {{ action.title }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
    <v-dialog v-model="descDialog" width="500">
      <v-card v-if="!!description">
        <v-card-title v-if="!!description.title" class="text-h5 grey lighten-2">
          {{ description.title }}
        </v-card-title>
        <v-card-text>
          <br />
          <div v-html="description.content"></div>
        </v-card-text>
        <v-divider></v-divider>
        <v-card-actions class="justify-center">
          <v-btn
            v-for="(action, aindex) in description.actions"
            :key="'actionKey' + aindex"
            :color="action.color"
            @click="nextDescription()"
          >
            {{ action.title }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
    <v-dialog v-model="invoiceDialog" width="500">
      <v-card style="font-size: 13px">
        <v-card-title class="text-h5 grey lighten-2">
          <span :class="{ 'text-decoration-line-through': !invoiceNotice }">
            精算 {{ formattedInvoiceDate }}
          </span>
          {{ invoiceNotice ? '' : '終了' }}
        </v-card-title>
        <input
          v-model.number="memberCount"
          type="number"
          min="1"
          class="input-amount ml-2 mt-4"
        />人
        <div class="card-caption ml-5 mt-3">全取得アイテム</div>
        <div v-for="(item, iIndex) in resultItems" :key="'iIndex' + iIndex">
          <div class="mt-2 ml-3">{{ item.name }}</div>
          <input
            v-model.number="item.amount"
            type="number"
            min="0"
            class="input-amount ml-2"
          />個 ×
          <input
            v-model.number="item.price"
            type="number"
            min="0"
            class="input-zeny"
          />z <input type="checkbox" v-model="item.split" />人数割
        </div>
        <div class="mt-2 ml-3"
          >個別換金: {{ prizePrice.toLocaleString() }}z</div
        >
        <div class="card-caption ml-5 mt-3">余りアイテム</div>
        <div
          v-for="(remain, rIndex) in remains"
          :key="'rIndex' + rIndex"
          class="ml-3"
        >
          {{ remain }}
        </div>
        <div class="card-caption ml-5 mt-3">余りアイテム査定価格</div>
        <input
          v-model.number="auctionPrice"
          type="number"
          min="0"
          class="input-zeny ml-2"
        />z ({{ formatAuction }})
        <div class="card-caption ml-5 mt-3">1人あたり</div>
        <div
          v-for="(prize, pIndex) in perPrize.prizes"
          :key="'pIndex' + pIndex"
          class="ml-3"
        >
          {{ prize.name }} {{ prize.amount }}個
        </div>
        <div class="ml-3 d-flex flex-row align-center">
          <div>{{ perPrize.zeny.toLocaleString() }}z</div>
          <v-btn icon ripple class="ml-1">
            <v-icon @click="copyPerPrize">mdi-content-copy</v-icon>
          </v-btn>
        </div>
        <v-divider></v-divider>
        <v-card-actions class="justify-space-between">
          <v-btn
            v-if="invoiceNotice"
            color="red lighten-2"
            dark
            @click="trashInvoice"
          >
            精算終了
          </v-btn>
          <v-btn color="primary" text @click="invoiceDialog = false">
            閉じる
          </v-btn>
          <v-btn v-if="invoiceNotice" color="info" @click="updateInvoice">
            変更の適用
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
    <div class="d-flex justify-space-between">
      <div style="font-size: 0.8em">
        12/31
        <a href="https://yapparo.net/blog?post=34">サポートアプリ</a
        >2.4（簡易精算機能の追加）<br />
        20240118
        「/」を含む名前で参加するとその後「/」前部分の名前で参加できないバグを修正<br />
        例: 「富士/Fuji」で参加し、その後「富士」で参加するとクラッシュ
      </div>
      <div class="d-flex align-end flex-column">
        <!-- <v-btn
          color="orange"
          @click="openDonateInfo()"
          dark
          small
          class="mb-1"
        >
          協会案内
        </v-btn> -->
        <v-tooltip v-model="tooltip" bottom>
          <template v-slot:activator="{ on }">
            <v-btn v-if="true" color="info" small @click="tooltip = !tooltip">
              使い方
            </v-btn>
            <v-btn v-else color="info" small v-on="on"> 使い方 </v-btn>
          </template>
          <div
            class="d-flex justfiy-center align-center"
            style="flex-direction: column; pointer-events: initial"
            @click="tooltip = false"
          >
            <div class="text-center">
              チェックシートをメンバーと共同編集しましょう。<br />
              名前と合言葉か、専用URLから参加できます。<br />
              携帯端末に対応している（多分）ので、攻略中はスマホ等で開くと便利です。<br />
              なお一部マップはPCでログを取る必要があります。
            </div>
            <div class="mt-2 text-center">
              <b>・マップの作り方</b><br />
              初期WPの数からマップ選択（今後パターンが増えた場合、外す可能性があります）
            </div>
            <div>
              <v-img :src="'/help/infinity-wp8.png'"></v-img>
            </div>
            <div>
              <v-img :src="'/help/infinity-wp8shortcut.png'"></v-img>
            </div>
            <div class="mt-1">WPが2個の時は探検家を呼んでsavechatし、</div>
            <div>
              <v-img :src="'/help/infinity-explorer.png'"></v-img>
            </div>
            <div>
              <v-img :src="'/help/infinity-savechat.png'"></v-img>
            </div>
            <div class="mt-1">「ログを読む」ボタンを押してください。</div>
            <div>
              <v-img :src="'/help/infinity-chat.png'"></v-img>
            </div>
          </div>
        </v-tooltip>
        <v-tooltip v-model="hightooltip" bottom width="500">
          <template v-slot:activator="{ on }">
            <v-btn
              v-if="true"
              class="mt-1"
              color="primary"
              small
              @click="hightooltip = !hightooltip"
            >
              追加機能1
            </v-btn>
            <v-btn v-else class="mt-1" color="primary" small v-on="on">
              追加機能1
            </v-btn>
          </template>
          <div
            class="d-flex justfiy-center align-center"
            style="flex-direction: column; pointer-events: initial"
            @click="hightooltip = false"
          >
            <div class="mt-2 text-center">
              <b>・参加メンバーリスト</b><br />
              部屋選択状態（後述）と５分タイマーが全員に共有されます。<br />
              並びは名前順なので、整列したい時は名前の先頭に番号などを付けてください。<br />
              また、複数端末で操作する場合は同じ名前で開くと統一できます。<br />
              ※2022/06/15からルート割当と編集が可能
            </div>
            <div>
              <v-img :src="'/help/infinity-timer.png'"></v-img>
            </div>
            <div class="mt-2 text-center">
              <b>・なぞって部屋選択</b><br />
              部屋をなぞって複数選択できます。<br />
              自分の選択は赤枠+右下番号、メンバーの選択は右上のバッジで表されます。<br />
              ３人以上は人数を表すバッジになります。
            </div>
            <div>
              <v-img :src="'/help/infinity-select.png'"></v-img>
            </div>
            <div class="text-center">
              WP4~8マップでは選択状態が保存されるので、狩りを始める前の検討もできます。<br />
              ※携帯端末では指位置の追跡判定がマウスよりかなり重く、<br />
              マップ内でスワイプスクロールできない副作用もあるので<br />
              適宜ページ下部のOFFボタンを使ってください<br /><br />
              選択した部屋は、下のボタンで一斉チェックできます。<br />
              ※WP4~8マップは宝箱部屋だけチェックするチームもあるそうです。
            </div>
            <div>
              <v-img :src="'/help/infinity-selectsupport.png'"></v-img>
            </div>
            <div class="mt-2 text-center">
              <b>・部屋の塗り分け</b><br />
              ペンを選んだ状態で部屋を選択すると色を塗れます（WP4~8マップのみ）。<br />
              塗り分けはシート内共用なのでやる気のある人がやってください。
            </div>
            <div>
              <v-img :src="'/help/infinity-colormap.png'"></v-img>
            </div>
          </div>
        </v-tooltip>
        <v-btn class="mt-1" color="primary" small @click="openManual2()">
          6月追加機能
        </v-btn>
        <v-btn class="mt-1" color="primary" small @click="openShortcutInfo()">
          SCキー一覧
        </v-btn>
      </div>
    </div>
    <div v-if="!joined" class="d-flex flex-column align-center">
      <v-text-field
        label="シート名"
        :rules="rules2"
        hide-details="auto"
        v-model="partyName"
        :disabled="sheetId.length > 0"
      ></v-text-field>
      <v-text-field
        label="合言葉"
        :rules="rules3"
        hide-details="auto"
        v-model="password"
        :disabled="sheetId.length > 0"
      ></v-text-field>
      <v-text-field
        label="お名前"
        :rules="rules1"
        hide-details="auto"
        v-model="name"
      ></v-text-field>
      <v-btn
        v-if="sheetId.length == 0"
        color="primary"
        @click="createSheet"
        class="mt-2"
      >
        シートを作成
      </v-btn>
      <v-btn color="info" @click="joinSheet" class="mt-2">
        シートログイン
      </v-btn>
      <div v-if="routeView">
        <v-card-text style="padding-bottom: 0">
          <div
            class="d-flex align-center flex-wrap"
            style="max-width: 480px; color: #00000099; margin-bottom: -30px"
          >
            <div style="margin-bottom: -12px" class="d-flex align-center">
              <strong class="mr-1">ルートプレビュー</strong>
              <v-btn color="info" @click="infoRouteSpec()" small>
                ルート性能
              </v-btn>
            </div>
            <v-radio-group v-model="previewRoot" row>
              <v-radio
                v-for="n in 12"
                :key="'previewRadio' + n"
                :color="playerColor(n)"
                :label="`ルート${('0' + n).slice(-2)}`"
                :value="n"
              ></v-radio>
              <v-radio
                :key="'previewRadioNull'"
                label="未選択"
                :value="null"
              ></v-radio>
            </v-radio-group>
          </div>
          <div>
            <v-radio-group v-model="joinWithEntry" row>
              <template v-slot:label>
                <strong>ログイン時に選択ルートで自動参加</strong>
              </template>
              <v-radio label="する" :value="true"></v-radio>
              <v-radio label="しない" :value="false"></v-radio>
            </v-radio-group>
          </div>
        </v-card-text>
      </div>
      <div
        v-if="routeView"
        class="d-flex align-center flex-wrap justify-center"
        style="position: relative; gap: 8px"
      >
        <div
          v-for="wpIndex in [0, 1, 2, 3, 4]"
          class="d-flex flex-column align-center justify-center"
        >
          <div>WP{{ [4, 5, 6, 7, 8][wpIndex] }}</div>
          <div
            v-for="row in 19"
            :key="'row' + row"
            class="d-flex flex-row align-center"
          >
            <div
              v-for="col in 9"
              :key="'col' + col"
              class="d-flex flex-column align-center preview"
              :class="[
                'obj-' + previewObjectType(wpIndex, row, col),
                (row - 1) % 2 == 0 ? 'height-full' : 'height-half',
                (col - 1) % 2 == 0 ? 'width-full' : 'width-half',
                previewWps[wpIndex].includes(roomNumber(row, col))
                  ? 'warp'
                  : '',
              ]"
              style="position: relative"
            >
              <div class="warp-outer text-center preview">🔻</div>
              <div
                v-if="previewMapColors(wpIndex, row, col).length > 0"
                class="overlay"
                :style="{
                  background: `linear-gradient(135deg, ${previewMapColors(
                    wpIndex,
                    row,
                    col,
                  ).join(',')}${
                    previewMapColors(wpIndex, row, col)[1]
                      ? ''
                      : ', ' + previewMapColors(wpIndex, row, col)[0]
                  })`,
                }"
              ></div>
              <div
                v-if="previewObjectType(wpIndex, row, col) === 'room'"
                class="room-number"
                style="
                  position: relative;
                  width: 100%;
                  height: calc(100% + 6px);
                  z-index: 1;
                "
              >
                {{ roomNumber(row, col) }}
              </div>
            </div>
          </div>
        </div>
      </div>
      <v-dialog v-model="resetDialog" width="500">
        <template v-slot:activator="{ on, attrs }">
          <v-btn color="error" v-bind="attrs" v-on="on" class="mt-2">
            アプリが起動後1分で落ちる場合
          </v-btn>
        </template>
        <v-card>
          <v-card-title class="text-h5 grey lighten-2">
            シートが変ですか？
          </v-card-title>
          <v-card-text>
            <br />
            v2.1までのアプリは、シートのログイン履歴が壊れた時に、ログイン後1分でクラッシュします。<br />
            v2.2では修正しましたが、履歴を消すボタンも用意しました。
          </v-card-text>
          <v-divider></v-divider>
          <v-card-actions>
            <v-btn color="red lighten-2" dark @click="resetHistory">
              ログイン履歴をリセット
            </v-btn>
            <v-spacer></v-spacer>
            <v-btn color="primary" text @click="resetDialog = false">
              キャンセル
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-dialog>
      <v-dialog v-model="resetTreasureDialog" width="500">
        <template v-slot:activator="{ on, attrs }">
          <v-btn color="error" v-bind="attrs" v-on="on" class="mt-2">
            レバ直宝箱リセット
          </v-btn>
        </template>
        <v-card>
          <v-card-title class="text-h5 grey lighten-2">
            シートが停止しましたか？
          </v-card-title>
          <v-card-text>
            <br />
            レバ直ルート可視化機能は再帰的探索を行うため、ブラウザが止まってしまう可能性があります。<br />
            その場合はこのボタンでリセット後、ログインし直して下さい。
          </v-card-text>
          <v-divider></v-divider>
          <v-card-actions>
            <v-btn color="red lighten-2" dark @click="resetTreasure">
              リセットする
            </v-btn>
            <v-spacer></v-spacer>
            <v-btn color="primary" text @click="resetTreasureDialog = false">
              キャンセル
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-dialog>
      <div class="text-center mb-2" style="font-size: 0.7em">
        何か起きて入れなくなったりデータが変になった時に押してください。<br />シートが消えるわけではなく、合言葉やURLはそのまま使えます（完全に壊れていなければ）。
      </div>
    </div>
    <div v-else>
      <div
        v-if="!routeView && sheetId.length > 0"
        class="d-flex flex-column align-center"
      >
        <div class="d-flex align-center flex-wrap" style="min-height: 50px">
          <div>見てる人 :</div>
          <div
            v-for="(user, userIndex) in users"
            :key="'user' + userIndex"
            :style="{
              display: isRecent(user.joined) ? 'block' : 'none',
              'font-weight': user.name == name ? 700 : 400,
            }"
            class="ml-1"
          >
            {{ user.name == name ? name + ' (自分)' : user.name }}
          </div>
        </div>
        <div>シート名 : {{ this.partyName }}</div>
        <div>合言葉 : {{ this.password }}</div>
        <div>URL : https://yapparo.net/social/infinity?id={{ sheetId }}</div>
        <div class="d-flex align-center mt-1">
          <v-btn
            :color="mapShare ? 'info' : 'error'"
            small
            @click="toggleMapShare()"
            class="mt-1"
          >
            {{ mapShare ? '部屋選択共有：ON' : '部屋選択共有：OFF' }}
          </v-btn>
          <div class="ml-1" style="font-size: 0.7em">
            ※１人で各マップを<br />確認・変更する時OFFにして下さい
          </div>
        </div>
      </div>
    </div>
    <div v-if="!routeView" class="d-flex flex-column align-center container">
      <div class="d-flex align-center mt-1">
        <map-drop></map-drop>
        <v-btn color="info" small @click="capture()" class="ml-2">
          キャプ
        </v-btn>
      </div>
      <div class="d-flex align-end">
        <div style="width: 110px" class="vanish-if-sp"></div>
        <v-btn
          :color="mapString != fourPreset ? 'info' : 'primary'"
          small
          @click="four"
          class="ma-1"
        >
          WP4
        </v-btn>
        <v-btn
          :color="mapString != fivePreset ? 'info' : 'primary'"
          small
          @click="five"
          class="ma-1"
        >
          WP5
        </v-btn>
        <v-btn
          :color="mapString != sixPreset ? 'info' : 'primary'"
          small
          @click="six"
          class="ma-1"
        >
          WP6
        </v-btn>
        <v-btn
          :color="mapString != sevenPreset ? 'info' : 'primary'"
          small
          @click="seven"
          class="ma-1"
        >
          WP7
        </v-btn>
        <v-btn
          :color="mapString != eightPreset ? 'info' : 'primary'"
          small
          @click="eight"
          class="ma-1"
        >
          WP8
        </v-btn>
        <div style="width: 110px" class="d-flex align-center vanish-if-sp">
          <v-btn
            color="green lighten-2"
            icon
            @click="floorPrev"
            :disabled="floor <= 1"
          >
            <v-icon>mdi-arrow-left-circle</v-icon>
          </v-btn>
          <div
            style="
              line-height: 1;
              margin-top: 2px;
              width: 35px;
              text-align: center;
            "
          >
            {{ floor }}F
          </div>
          <v-btn
            color="green lighten-2"
            icon
            @click="floorNext"
            :disabled="50 <= floor"
          >
            <v-icon>mdi-arrow-right-circle</v-icon>
          </v-btn>
        </div>
      </div>
      <div class="d-flex flex-row mt-1" style="user-select: none">
        <div class="d-flex flex-column align-end" style="width: 110px">
          <div class="d-flex align-center">
            <div class="d-flex align-center">
              <v-tooltip v-model="entryDialog" bottom>
                <template v-slot:activator="{ on }">
                  <v-btn
                    v-if="true"
                    color="green lighten-2"
                    icon
                    @click="entryDialog = !entryDialog"
                  >
                    <v-icon>mdi-help-circle-outline</v-icon>
                  </v-btn>
                  <v-btn
                    v-else
                    color="green lighten-2"
                    icon
                    v-on="on"
                    @click="entryDialog = !entryDialog"
                  >
                    <v-icon>mdi-help-circle-outline</v-icon>
                  </v-btn>
                </template>
                <div
                  @click="entryDialog = false"
                  style="pointer-events: initial"
                >
                  ここに名前がある人は、５分タイマーと部屋選択とルート割当を共有できます。<br />
                  複数の端末でシートを開く場合は、同じ名前を使ってください。<br />
                  狩りに参加していない名前は、混乱の元になるため削除してください。
                </div>
              </v-tooltip>
              <v-dialog v-model="entryRootDialog" width="500">
                <v-card>
                  <v-card-title class="text-h5 grey lighten-2">
                    参加ルート選択:&nbsp;{{ selectedEntryName }}
                  </v-card-title>
                  <v-card-text>
                    <br />
                    <div class="d-flex align-center flex-wrap">
                      <v-radio-group v-model="selectedEntryRoot" row>
                        <v-radio
                          v-for="n in 12"
                          :key="'rootRadio' + n"
                          :color="playerColor(n)"
                          :label="`${('0' + n).slice(-2)}`"
                          :value="n"
                        ></v-radio>
                        <v-radio
                          :key="'rootRadioNull'"
                          label="未選択"
                          :value="null"
                        ></v-radio>
                      </v-radio-group>
                    </div>
                    <div v-if="name === selectedEntryName">
                      <div>ルート色の可視化</div>
                      <v-radio-group v-model="rootVisibility" row>
                        <v-radio label="全ルート" :value="true"></v-radio>
                        <v-radio
                          label="自分のルートのみ"
                          :value="false"
                        ></v-radio>
                      </v-radio-group>
                    </div>
                  </v-card-text>
                  <v-divider></v-divider>
                  <v-card-actions>
                    <v-btn color="red lighten-2" dark @click="entryWithRoot"
                      >決定</v-btn
                    >
                    <v-spacer></v-spacer>
                    <v-btn
                      color="primary"
                      text
                      @click="entryRootDialog = false"
                    >
                      キャンセル
                    </v-btn>
                  </v-card-actions>
                </v-card>
              </v-dialog>
              <v-btn color="info" small @click="entry" class="mr-1 mb-2 mt-1"
                >参加
              </v-btn>
            </div>
          </div>
          <div v-for="(player, pIndex) in entries" :key="'cooltime' + pIndex">
            <div class="d-flex align-center mr-1">
              <v-btn
                color="red lighten-2"
                icon
                class="mr-2"
                @click="disEntry(player.name)"
              >
                <v-icon>mdi-close-circle-outline</v-icon>
              </v-btn>
              <div
                :key="'cooltimeRender' + playerWithCooltime + pIndex"
                style="white-space: nowrap; line-height: 1; text-align: right"
                :style="{ 'font-weight': player.name == name ? 700 : 400 }"
              >
                {{ player.name == name ? name + ' (自分)' : player.name }}<br />
                <span
                  :style="{
                    color:
                      calcCooltime(player.cooltime) == 'OK'
                        ? 'green'
                        : '#C71585',
                  }"
                  >{{ calcCooltime(player.cooltime) }}</span
                >
              </div>
              <v-btn
                icon
                small
                class="mx-1"
                @click="editEntry(player)"
                :style="{
                  'background-color': playerColor(player.root || null),
                }"
              >
                <span :style="{ color: textColor[player.root - 1 || 0] }">{{
                  player.root || 'N'
                }}</span>
              </v-btn>
            </div>
          </div>
          <v-btn
            v-if="entering"
            color="info"
            small
            @click="startCooltime"
            class="mr-1 mb-1 mt-auto"
          >
            {{ cooling ? 'リセット' : '５分タイマー' }}
          </v-btn>
        </div>
        <div>
          <div
            id="capture-container"
            class="d-flex flex-column align-center capture-container"
          >
            <div class="d-flex flex-column align-center map-container">
              <div
                :key="'object-' + renderKey"
                class="d-flex flex-column align-center"
                style="position: relative"
              >
                <div
                  v-for="row in 19"
                  :key="'row' + row"
                  class="d-flex flex-row align-center"
                >
                  <div
                    v-for="col in 9"
                    :key="'col' + col"
                    class="d-flex flex-column align-center"
                    :class="[
                      'obj-' + objectType(row, col),
                      (row - 1) % 2 == 0 ? 'height-full' : 'height-half',
                      (col - 1) % 2 == 0 ? 'width-full' : 'width-half',
                      selectingRoom(row, col).length > 0
                        ? 'selecting-room'
                        : '',
                      dragging ? 'clicking' : '',
                      wps.includes(roomNumber(row, col)) ? 'warp' : '',
                      inShortcut(row, col) ? 'in-shortcut' : '',
                      treasureRoom.row === row && treasureRoom.col === col
                        ? 'treasure-room'
                        : '',
                    ]"
                    style="position: relative"
                    :style="{
                      'border-color':
                        selectingRoom(row, col).length > 0 && draft.length > 1
                          ? penColorCode
                          : '',
                    }"
                    :id="`row${row}col${col}`"
                    @click="checkRoom(row, col)"
                    @mousedown="onDrag(row, col)"
                    @mouseenter="mouseEnter(row, col)"
                    @mousemove="onMove()"
                    @touchstart="onDrag(row, col, $event)"
                    @touchmove="onTouchMove(row, col, $event)"
                  >
                    <div class="warp-outer text-center">🔻</div>
                    <div
                      v-if="mapColors(row, col).length > 0"
                      class="overlay"
                      :style="{
                        background: `linear-gradient(135deg, ${mapColors(
                          row,
                          col,
                        ).join(',')}${
                          mapColors(row, col)[1]
                            ? ''
                            : ', ' + mapColors(row, col)[0]
                        })`,
                      }"
                    ></div>
                    <div
                      v-if="objectType(row, col) == 'room'"
                      class="room-number"
                      style="
                        position: relative;
                        width: 100%;
                        height: calc(100% + 6px);
                        z-index: 1;
                      "
                    >
                      {{ roomNumber(row, col) }}
                      <div
                        v-for="(selectNumber, selectIndex) in allSelectingRoom(
                          row,
                          col,
                        )"
                        :key="'selectedIndex' + selectIndex"
                      >
                        <div
                          v-show="allSelectingRoom(row, col).length < 3"
                          style="
                            position: absolute;
                            right: 0;
                            font-size: 12px;
                            color: white;
                            font-weight: 400;
                            background-color: teal;
                            border-radius: 50%;
                            width: 14px;
                            height: 14px;
                            line-height: 14px;
                            text-align: center;
                          "
                          :style="{ top: selectIndex * 13 + 2 + 'px' }"
                        >
                          {{ selectNumber }}
                        </div>
                        <div
                          v-show="selectIndex == 2"
                          style="
                            position: absolute;
                            right: 0;
                            font-size: 12px;
                            color: white;
                            font-weight: 400;
                            background-color: orangered;
                            border-radius: 50%;
                            width: 14px;
                            height: 14px;
                            line-height: 14px;
                            text-align: center;
                            top: 2px;
                          "
                        >
                          {{ allSelectingRoom(row, col).length }}
                        </div>
                      </div>
                      <div
                        v-show="selectingRoom(row, col).length > 0"
                        style="
                          position: absolute;
                          right: 0;
                          bottom: 0;
                          font-size: 12px;
                          color: white;
                          font-weight: 400;
                          background-color: black;
                          border-radius: 50%;
                          width: 14px;
                          height: 14px;
                          line-height: 15px;
                          text-align: center;
                        "
                      >
                        <div>
                          {{
                            selectingRoom(row, col)[
                              selectingRoom(row, col).length - 1
                            ]
                          }}
                        </div>
                      </div>
                    </div>
                    <input
                      v-if="objectType(row, col) == 'room'"
                      type="checkbox"
                      class="checker"
                      :id="'roomChecker' + roomNumber(row, col)"
                      :checked="isCheckedRoom(row, col)"
                      style="
                        pointer-events: none;
                        z-index: 1;
                        position: absolute;
                        bottom: 0;
                        left: 0;
                        margin: auto;
                      "
                    />
                  </div>
                </div>
                <div
                  v-if="shortcut"
                  class="shortcut-cover d-flex align-center justify-center"
                ></div>
                <div
                  v-if="leverGuard"
                  class="lever-guard d-flex align-center justify-center"
                >
                  <v-icon id="lever-guard" x-large color="yellow"
                    >mdi-hand-back-left</v-icon
                  >
                </div>
              </div>
            </div>
            <div id="capture-info" class="capture-info" style="display: none">
              <div style="font-weight: bold">
                <div id="capture-floor"> </div>
                <div> ・階層 </div>
              </div>
              <div style="font-weight: bold">
                <div id="capture-date"> </div>
                <div> ・記録時刻 </div>
              </div>
              <div>
                <div> powered by yapparo.net </div>
              </div>
            </div>
          </div>
        </div>
        <div class="d-flex flex-column align-center" style="width: 110px">
          <div class="d-flex flex-column align-center vanish-if-sp">
            <v-dialog v-model="resetSearchDialog" width="500">
              <template v-slot:activator="{ on, attrs }">
                <v-btn
                  color="red lighten-2 ml-1"
                  dark
                  v-bind="attrs"
                  v-on="on"
                  style="width: 80px"
                >
                  リセット
                </v-btn>
              </template>
              <v-card>
                <v-card-title class="text-h5 grey lighten-2">
                  探索状態をリセット
                </v-card-title>
                <v-card-text>
                  <br />
                  全ての宝箱のチェックを外し、階層を0Fに戻します。
                </v-card-text>
                <v-divider></v-divider>
                <v-card-actions>
                  <v-btn color="red lighten-2" dark @click="resetDive()"
                    >リセット</v-btn
                  >
                  <v-spacer></v-spacer>
                  <v-btn
                    color="primary"
                    text
                    @click="resetSearchDialog = false"
                  >
                    キャンセル
                  </v-btn>
                </v-card-actions>
              </v-card>
            </v-dialog>
            <div>
              <v-icon :color="dangerTreasure ? 'red' : ''"
                >mdi-treasure-chest</v-icon
              >
            </div>
            <div
              v-for="(treasure, tindex) in sortedTreasures"
              :key="'tindex' + tindex"
              @click="toggleTreasure(treasure.index, treasure.checked)"
              class="d-flex align-center"
              :class="{ dangerTreasure: dangerTreasure && tindex === 0 }"
            >
              <input
                type="checkbox"
                :class="{ active: tindex === 0 }"
                :checked="treasure.checked"
                style="pointer-events: none"
              />
              <div>&nbsp;{{ treasure.info }}</div>
            </div>
          </div>
          <div style="font-size: 0.7em; width: 100px" class="vanish-if-sp pl-1">
            WP4~8マップは<br />塗り分けられます
          </div>
          <v-btn
            color="info"
            @click="infoRouteSpec()"
            class="vanish-if-sp"
            small
          >
            ルート性能
          </v-btn>
          <v-btn
            color="primary"
            @click="palette = !palette"
            class="mt-1 vanish-if-sp"
            small
          >
            パレット
          </v-btn>
          <div
            v-if="palette"
            class="d-flex flex-column align-center vanish-if-sp"
          >
            <div class="d-flex align-center">
              <v-btn
                color="green lighten-2"
                icon
                @click="palettePrev"
                :disabled="paletteNumber <= 1"
              >
                <v-icon>mdi-arrow-left-circle</v-icon>
              </v-btn>
              <div
                style="
                  line-height: 1;
                  margin-top: 2px;
                  width: 15px;
                  text-align: center;
                "
              >
                {{ paletteNumber }}
              </div>
              <v-btn
                color="green lighten-2"
                icon
                @click="paletteNext"
                :disabled="4 <= paletteNumber"
              >
                <v-icon>mdi-arrow-right-circle</v-icon>
              </v-btn>
              <v-tooltip bottom>
                <template v-slot:activator="{ on, attrs }">
                  <v-icon color="green lighten-2" dark v-bind="attrs" v-on="on">
                    mdi-help-circle-outline
                  </v-icon>
                </template>
                <span
                  >ルートの色分けを変更できます<br />※見た目のみの変更です。ルート設定は変わりません。</span
                >
              </v-tooltip>
            </div>
            <div
              v-for="(color, cindex) in colors"
              :key="'cindex' + cindex"
              class="d-flex align-center"
            >
              <v-btn
                :color="color"
                x-small
                @click="setPen(cindex + 1)"
                class="ma-1"
                :class="{
                  notselected: !!penNumber && penNumber - 1 !== cindex,
                }"
                :disabled="!isPresetmap"
              >
                <v-icon>mdi-pen</v-icon>
              </v-btn>
              <v-btn
                :color="color"
                x-small
                @click="clearPen(cindex + 1)"
                :disabled="!isPresetmap"
              >
                <v-icon>mdi-eraser</v-icon>
              </v-btn>
              <div>{{ ('0' + (cindex + 1)).slice(-2) }}</div>
            </div>
          </div>
          <v-btn
            v-if="penColor.length > 0"
            color="primary"
            small
            @click="setPen(null)"
            class="ml-1 mr-auto"
          >
            ペン解除
          </v-btn>
        </div>
      </div>
      <div class="d-flex flex-column align-center">
        <div class="d-flex align-center mt-1">
          <div v-if="leverGuard" class="d-flex align-center">
            <v-btn
              color="red lighten-2"
              dark
              @click="leverGuardOff()"
              style="width: 80px"
            >
              レバーNG
            </v-btn>
          </div>
          <div v-else class="d-flex align-center">
            <v-btn
              color="info"
              dark
              @click="leverGuardOn()"
              style="width: 80px"
            >
              レバーOK
            </v-btn>
          </div>
          <div v-if="shortcut" class="d-flex align-center ml-1">
            <v-btn color="info" dark @click="shortcutOff()">
              直行ON&nbsp;
            </v-btn>
          </div>
          <div v-else class="d-flex align-center ml-1">
            <v-btn color="error" dark @click="shortcutOn()"> 直行OFF </v-btn>
          </div>
          <v-dialog v-model="dialog" width="500">
            <template v-slot:activator="{ on, attrs }">
              <v-btn
                color="red lighten-2 ml-1"
                dark
                v-bind="attrs"
                v-on="on"
                style="width: 80px"
              >
                全クリア
              </v-btn>
            </template>
            <v-card>
              <v-card-title class="text-h5 grey lighten-2">
                全てのチェックをクリア
              </v-card-title>
              <v-card-text>
                <br />
                階層の探索が終わりましたか？全ての部屋のチェックを外します。次の階層に移動したら、忘れずに次のマップ形状を設定してください。
              </v-card-text>
              <v-divider></v-divider>
              <v-card-actions>
                <v-btn color="red lighten-2" dark @click="clear">
                  クリアする
                </v-btn>
                <v-spacer></v-spacer>
                <v-btn color="primary" text @click="dialog = false">
                  キャンセル
                </v-btn>
              </v-card-actions>
            </v-card>
          </v-dialog>
        </div>
        <v-btn
          color="info"
          @click="checkNext()"
          :disabled="reserves.length < 2"
          class="mt-1"
          style="width: 80px"
        >
          次の部屋
        </v-btn>
        <div class="d-flex mt-1">
          <v-btn
            color="blue lighten-2"
            @click="checkAll()"
            :disabled="reserves.length < 2"
            class="mr-1"
            style="width: 120px"
          >
            選択部屋全<v-icon>mdi-check</v-icon>
          </v-btn>
          <v-btn
            color="primary"
            @click="setReserves([{ row: 0, col: 0 }])"
            :disabled="reserves.length < 2"
            style="width: 120px"
          >
            選択解除
          </v-btn>
        </div>
        <v-dialog v-model="commandDialog" width="500">
          <v-card>
            <v-card-title class="text-h5 grey lighten-2">
              コマンド設定: {{ (draftCommand.id + 1) % 10 }}
            </v-card-title>
            <v-card-text>
              <div>
                ブラウザSC: Shift+{{ (draftCommand.id + 1) % 10 }}&nbsp;
                アプリSC: Alt+Shift+{{ (draftCommand.id + 1) % 10 }}
              </div>
              <br />
              <div style="margin-bottom: -8px">コマンド名</div>
              <div class="d-flex align-center">
                <v-text-field v-model="draftCommand.name"></v-text-field>
              </div>
              <div style="margin-bottom: -8px">メッセージ再生</div>
              <div class="d-flex align-center">
                <v-text-field v-model="draftCommand.message"></v-text-field>
              </div>
              <div style="margin-bottom: -8px">
                他シートから色分けをロード<br />
                （同一シートでの構成対応、41,42Fのペイン避け等）<br />
                <b
                  >※元の色分けに上書きされるので、消えると困る場合は別のシートにバックアップを取って下さい</b
                >
              </div>
              <div class="d-flex align-center">
                <input
                  type="checkbox"
                  v-model="draftCommand.download"
                  style="width: 20px; height: 20px"
                />
                <v-text-field
                  v-model="draftCommand.sheetName"
                  class="ml-2"
                  label="シート名"
                  :disabled="!draftCommand.download"
                ></v-text-field>
                <v-text-field
                  v-model="draftCommand.sheetPass"
                  class="ml-2"
                  label="合言葉"
                  :disabled="!draftCommand.download"
                ></v-text-field>
              </div>
              <div>レバーガード</div>
              <div class="d-flex align-center">
                <input
                  type="checkbox"
                  v-model="draftCommand.leverGuardOn"
                  style="width: 20px; height: 20px"
                />
                <div class="mx-2">OFF → ON</div>
                <input
                  type="checkbox"
                  v-model="draftCommand.leverGuardOff"
                  style="width: 20px; height: 20px"
                />
                <div class="mx-2">ON → OFF</div>
              </div>
              <div class="mt-2">レバー直行</div>
              <div class="d-flex align-center">
                <input
                  type="checkbox"
                  v-model="draftCommand.shortcutOn"
                  style="width: 20px; height: 20px"
                />
                <div class="mx-2">OFF → ON</div>
                <input
                  type="checkbox"
                  v-model="draftCommand.shortcutOff"
                  style="width: 20px; height: 20px"
                />
                <div class="mx-2">ON → OFF</div>
              </div>
              <div class="mt-2">宝チェック</div>
              <div class="d-flex align-center">
                <input
                  type="checkbox"
                  v-model="draftCommand.foundTreasure"
                  style="width: 20px; height: 20px"
                />
                <div class="mx-2">する</div>
              </div>
              <div class="mt-2" style="margin-bottom: -4px">
                自動発火フロア<br />（フロアを進んだ時のみ判定され、CTがあります。必要に応じて手動操作を行って下さい。）
              </div>
              <div class="d-flex align-center flex-wrap">
                <div
                  v-for="(floor, findex) in draftCommand.floors"
                  :key="'findex' + findex"
                >
                  <v-text-field
                    label="階層"
                    type="number"
                    hide-details="auto"
                    min="0"
                    max="50"
                    v-model="draftCommand.floors[findex]"
                    class="floor-input mr-1"
                  ></v-text-field>
                </div>
                <div>
                  <v-btn icon @click="pushDraftFloor()"
                    ><v-icon>mdi-plus</v-icon></v-btn
                  >
                  <v-btn icon @click="popDraftFloor()"
                    ><v-icon>mdi-minus</v-icon></v-btn
                  >
                </div>
              </div>
            </v-card-text>
            <v-divider></v-divider>
            <v-card-actions>
              <v-btn color="red lighten-2" dark @click="submitCommand()">
                保存
              </v-btn>
              <v-spacer></v-spacer>
              <v-btn color="primary" text @click="commandDialog = false">
                キャンセル
              </v-btn>
            </v-card-actions>
          </v-card>
        </v-dialog>
        <div
          v-if="joined"
          v-for="command in commands"
          class="d-flex align-center commandline justify-space-between"
        >
          <div class="d-flex align-center">
            <div class="commandname">
              {{ (command.id + 1) % 10 }}: &nbsp;{{
                command.name || '名称未設定'
              }}
            </div>
          </div>
          <div class="d-flex align-center">
            <v-btn @click="dispatchCommand(command.id)" color="info"
              ><v-icon>mdi-arrow-right-drop-circle</v-icon></v-btn
            >
            <v-btn icon @click="selectCommand(command)" color="primary"
              ><v-icon>mdi-pen</v-icon></v-btn
            >
          </div>
        </div>
      </div>
    </div>
    <div class="d-flex flex-column align-center container">
      <v-btn
        :color="nazori ? 'info' : 'error'"
        small
        @click="toggleNazori()"
        class="mt-3"
      >
        {{ nazori ? 'なぞって部屋選択：ON' : 'なぞって部屋選択：OFF' }}
      </v-btn>
      <div style="font-size: 0.7em">
        ※この設定は、シートや名前と関係なく、<br />
        端末のCookieに個別に保存されます。
      </div>
      <v-btn
        :color="yomiage ? 'info' : 'error'"
        small
        @click="toggleYomiage()"
        class="mt-2"
      >
        {{ yomiage ? '機械音声ガイダンス：ON' : '機械音声ガイダンス：OFF' }}
      </v-btn>
      <div style="font-size: 0.7em">
        ※ONでもマナーモードやブラウザ設定が優先されます。<br />
        ※この設定も端末別のCookieに保存されます。
      </div>
      <g-g-copy class="pa-5" />
    </div>
  </div>
</template>

<script lang="ts">
  import { Component, Vue, Watch } from 'nuxt-property-decorator'
  import ItemCard from '~/components/ItemCard.vue'
  import MapDrop from '~/components/MapDrop.vue'
  import { initializeApp, getApps } from 'firebase/app'
  import { v4 as uuidv4 } from 'uuid'
  import Cookies from 'js-cookie'
  interface Prize {
    name: string
    amount: number
    price: number
    split: boolean
  }
  interface RGB {
    red: number
    green: number
    blue: number
  }

  const config = {
    apiKey: process.env.INFINITY_API_KEY,
    authDomain: process.env.INFINITY_AUTH_DOMAIN,
    databaseURL: process.env.INFINITY_DATABASE_URL,
    projectId: process.env.INFINITY_PROJECT_ID,
    storageBucket: process.env.INFINITY_STORAGE_BUCKET,
    messagingSenderId: process.env.INFINITY_MESSAGING_SENDER_ID,
    appId: process.env.INFINITY_APP_ID,
    measurementId: process.env.INFINITY_MEASUREMENT_ID,
  }
  if (getApps().length === 0) {
    // to avoid double initializing
    initializeApp(config)
  }
  import {
    Database,
    getDatabase,
    ref,
    child,
    get,
    set,
    update,
    onValue,
    serverTimestamp,
  } from 'firebase/database'

  @Component({
    head() {
      return {
        title: 'ファロス燈台地下迷宮マッピング | やっぱりROが好き！',
        meta: [
          {
            hid: 'description',
            name: 'description',
            content: '無限の空間マップ共同編集シート',
          },
        ],
      }
    },
    name: 'infinity',
    layout: 'infinity',
    components: {
      ItemCard,
      MapDrop,
    },
  })
  export default class Infinity extends Vue {
    capture() {
      this.$nextTick(function () {
        const dom = document.getElementById('capture-container')
        const captureInfo = document.getElementById('capture-info')
        const captureDate = document.getElementById('capture-date')
        const captureFloor = document.getElementById('capture-floor')
        const leverHand = document.getElementById('lever-guard')
        if (captureInfo && captureDate && captureFloor) {
          if (leverHand) {
            leverHand.style.display = 'none'
          }
          captureInfo.style.display = 'flex'
          captureDate.innerText = this.formatDate(new Date())
          captureFloor.innerText = this.floor + 'F'
          ;(this as any).$domtoimage
            .toPng(dom)
            .then(function (imgData: string) {
              if (leverHand) {
                leverHand.style.display = 'block'
              }
              captureInfo.style.display = 'none'
              const link = document.createElement('a')
              link.download = `${new Date().getTime()}.png`
              link.href = imgData
              link.click()
            })
        }
      })
    }
    routeView = false
    timestampDiff = 0
    fixedTime(): number {
      return new Date().getTime() + this.timestampDiff
    }
    infoDialog = false
    descDialog = false
    informations: Information[] = []
    descriptions: Information[] = []
    openDonateInfo() {
      this.descriptions = [this.donateInformation]
      this.descDialog = true
    }
    parseRoots(roots: Root[]): number[][] {
      const routesInRooms: number[][] = Array.from(
        new Array(50),
        () => new Array(0),
      )
      roots.forEach((root) => {
        root.rooms.forEach((room) => {
          if (room.row % 2 === 1 && room.col % 2 === 1) {
            routesInRooms[this.roomNumber(room.row, room.col) - 1].push(
              Number(root.color.replace('color', '')),
            )
          }
        })
      })
      return routesInRooms
    }
    routeSpec(): Information {
      const routesInRoomsAll: number[][][] = []
      routesInRoomsAll.push(this.parseRoots(this.fourRoots))
      routesInRoomsAll.push(this.parseRoots(this.fiveRoots))
      routesInRoomsAll.push(this.parseRoots(this.sixRoots))
      routesInRoomsAll.push(this.parseRoots(this.sevenRoots))
      routesInRoomsAll.push(this.parseRoots(this.eightRoots))
      const info: string = this.colors
        .map((color, index) => {
          const number: number = index + 1
          const rowMessage = `<div style="padding: 8px; min-width: 50%;"><b><span style="color: ${color};">●</span>ルート${number}</b><br/>`
          const assignAndWeight: {
            col: number
            assign: number
            weight: number
          }[] = [
            { col: 1, assign: 0, weight: 0 },
            { col: 2, assign: 0, weight: 0 },
            { col: 3, assign: 0, weight: 0 },
            { col: 4, assign: 0, weight: 0 },
            { col: 5, assign: 0, weight: 0 },
          ]
          ;[0, 1, 2, 3, 4].forEach((routeIndex) => {
            ;[0, 10, 20, 30, 40].forEach((col, colIndex) => {
              ;[0, 1, 2, 3, 4, 5, 6, 7, 8, 9].forEach((row) => {
                const roomIndex = col + row
                const room = routesInRoomsAll[routeIndex][roomIndex]
                if (room.includes(number)) {
                  assignAndWeight[colIndex].assign += 1
                  assignAndWeight[colIndex].weight += 1 / room.length
                }
              })
            })
          })
          return (
            rowMessage +
            assignAndWeight
              .filter((aw) => 0 < aw.assign)
              .sort((aw1, aw2) => {
                return aw2.assign - aw1.assign
              })
              .map((aw) => {
                return `${
                  aw.col
                }列 - 通過<span style="font-family: monospace; font-weight: bold;">${(
                  '--' + aw.assign
                )
                  .slice(-3)
                  .replace(
                    /-/g,
                    '&nbsp;',
                  )}</span> 分担込 <span style="font-family: monospace; font-weight: bold;">${this.precision(
                  aw.weight,
                )}</span>`
              })
              .join('<br/>') +
            '</div>'
          )
        })
        .join('')
      return {
        title: 'ルート性能',
        content: `<div class="d-flex flex-wrap">${info}</div>`,
        actions: [
          {
            title: 'OK',
            color: 'info',
            action: () => {},
          },
        ],
      }
    }
    precision(num: number): string {
      const fixed = '--' + Math.floor(num * 10) / 10
      return (fixed + (fixed.includes('.') ? '' : '.0'))
        .slice(-4)
        .replace(/-/g, '&nbsp;')
    }
    openManual2() {
      this.descriptions = [
        ...this.v2info,
        ...this.v3info,
        ...this.v4info,
        ...this.v5info,
        ...this.v6info,
      ]
      this.descDialog = true
    }
    openShortcutInfo() {
      this.descriptions = [this.shortcutInformation]
      this.descDialog = true
    }
    infoRouteSpec() {
      this.descriptions = [this.routeSpec()]
      this.descDialog = true
    }
    v2info: Information[] = [
      {
        title: '2022/06/15更新: ルート設定機能強化',
        content: `設定可能なルートが8色から12色になりました。<br/>
      後述のコマンド機能により、他のシートからルート設定をダウンロード可能になりました。<br/>
      参加ルートを指定し、担当ルートのみ視覚化できるようになりました。<br/>
      <img src="/infinity/myroute.png" style="max-width: 100%;">
      `,
        actions: [
          {
            title: 'OK',
            color: 'info',
            action: () => {},
          },
        ],
      },
      {
        title: '2022/06/15更新: 直行ルートの可視化',
        content: `いわゆる「レバ直」ルートを可視化します。<br/>
      再帰的探索によりランダムマップでも機能します。<br/>
      <img src="/infinity/shortcut.png" style="max-width: 100%;"><br/>
      各部屋の重み付けは以下の通りです。<br/>
      1,2,3,4,6,7,8,9 - 1<br/>
      11,12,13,14,16,17,18,19 - 1.1<br/>
      21,22,23,24,26,27,28,29 - 1.2<br/>
      31,32,33,34,36,37,38,39 - 1.3<br/>
      41,42,43,44,46,47,48,49 - 1.4<br/>
      5,10,15,20,25,35,45 - 2.5<br/>
      30,40,50 - 3.5`,
        actions: [
          {
            title: 'OK',
            color: 'info',
            action: () => {},
          },
        ],
      },
      {
        title: '2022/06/15更新: 階層設定機能',
        content: `探索中の階層を設定可能になりました。<br/>
      段階別の宝箱チェックのほか、<br/>
      後述の機能と合わせ絶大な効力を（多分）発揮します。<br/>
      <img src="/infinity/floor.png" style="max-width: 100%;">`,
        actions: [
          {
            title: 'OK',
            color: 'info',
            action: () => {},
          },
        ],
      },
      {
        title: '2022/06/15更新: コマンド機能',
        content: `操作の組み合わせを10個まで登録できます。<br/>
      キーボード操作に対応している他、階層を登録すると自動発火します。<br/>
      <img src="/infinity/command.png" style="max-width: 100%;">`,
        actions: [
          {
            title: 'OK',
            color: 'info',
            action: () => {},
          },
        ],
      },
      {
        title: '2022/06/15更新: 機械音声ガイダンス',
        content: `階層アナウンスに加え、コマンドに設定した文章を機械音声が読み上げます。<br/>
      例1: 「6F, AさんBさん聖域です」<br/>
      例2: 「41F, 反射回避ルートにします」<br/>
      不要な場合はページ下部のボタンでOFFにしてください。<br/>
      設定は端末別のCookieに保存されます。`,
        actions: [
          {
            title: 'OK',
            color: 'info',
            action: () => {},
          },
        ],
      },
      {
        title: '2022/06/15更新: SCキー機能',
        content: `マップ設定や階層移動などの基本操作を、アプリやブラウザからキーボードで行えるようになりました。<br/>
      詳細はページ右上の「SCキー一覧」を確認してください。`,
        actions: [
          {
            title: 'OK',
            color: 'info',
            action: () => {},
          },
        ],
      },
      {
        title: '2022/06/15更新: サポートアプリv2.0',
        content: `・前述のSCキー機能の追加<br/>
      ・新規作成直後のシートにログインするとクラッシュする不具合を修正<br/>
      ページ左上のリンクからダウンロードしてください。`,
        actions: [
          {
            title: 'OK',
            color: 'info',
            action: () => {},
          },
        ],
      },
    ]
    v3info: Information[] = [
      {
        title: '2022/06/16更新: バグ修正',
        content: `・Shit+0でコマンド0が動かない問題を修正<br/>
      ・直行モード時で0行部屋が明るくならなかった問題を修正`,
        actions: [
          {
            title: 'OK',
            color: 'info',
            action: () => {},
          },
        ],
      },
      {
        title: '2022/06/16更新: サポートアプリv2.1',
        content: `・アプリのWP設定SCを追加<br/>
      「Alt」+「Shift」+「A」、「S」、「D」、「F」、「G」<br/>
      ・アプリのSCでクリアするとチェックが止まる場合がある問題を修正<br/>
      ・一部のスレッド管理関連のクラッシュを修正<br/>
      <b>※Alt+ShiftはIMEの入力言語切替SCとダブっています。必要に応じてそちらの割当を変更してください。</b><br/>
      ページ左上のリンクからダウンロードしてください。`,
        actions: [
          {
            title: 'OK',
            color: 'info',
            action: () => {},
          },
        ],
      },
    ]
    v4info: Information[] = [
      {
        title: '2022/06/17更新: サポートアプリv2.2',
        content: `<b>・ログイン後1分経過時にクラッシュする問題を修正</b><br/>
      ※稀にシート内のログイン履歴が壊れて発生していました。<br/>
      ・テンキーショートカットの判定が端末仕様依存すぎたので削除<br/>
      ※今後はAlt+Shift+ASDFGを使用して下さい。<br/>
      ページ左上のリンクからダウンロードしてください。`,
        actions: [
          {
            title: 'OK',
            color: 'info',
            action: () => {},
          },
        ],
      },
    ]
    v5info: Information[] = [
      {
        title: '2022/06/19更新: 直行ルートと宝箱',
        content: `直行モード時、部屋クリックで宝箱部屋を設定できます。<br/>
      中間マップに数人の担当者を残して宝箱をサーチ・設定してください。<br/>
      直行ルートの消化を前提とし、宝箱への最短ルートを追加探索します。<br/>
      <b>※組み合わせによっては計算できず止まる可能性があります。その場合はログイン画面で「レバ直宝箱リセット」ボタンを押して下さい。</b><br/>
      <img src="/infinity/shortcutTreasure.png" style="max-width: 100%;">`,
        actions: [
          {
            title: 'OK',
            color: 'info',
            action: () => {},
          },
        ],
      },
      {
        title: '2022/06/19更新: ルート性能計測',
        content: `設定した各色のルートについて、列別の割当量を視覚化します。<br/>
      <img src="/infinity/routeSpec.png" style="max-width: 100%;">`,
        actions: [
          {
            title: 'OK',
            color: 'info',
            action: () => {},
          },
        ],
      },
    ]
    v6info: Information[] = [
      {
        title: '2022/06/26更新: ルートプレビュー',
        content: `URLからシートを開いた時、ルート一覧が表示されます。<br/>
      <img src="/infinity/routePreview.png" style="max-width: 100%;">`,
        actions: [
          {
            title: 'OK',
            color: 'info',
            action: () => {},
          },
        ],
      },
      {
        title: '2022/06/26更新: パレット追加',
        content: `ルートの色分けパレットを4種類から選べるようになりました。<br/>
      シート別に保存され、デフォルトは1番です。<br/>
      <img src="/infinity/changePalette.png" style="max-width: 100%;">`,
        actions: [
          {
            title: 'OK',
            color: 'info',
            action: () => {},
          },
        ],
      },
    ]
    donateInformation: Information = {
      title: '',
      content: `このサイトが役に立ったと思ったら、<br/>
    1人1回利用につき魔法石1個を目安に<br/>
    B鯖プロ66,71付近の「富士協会」(8248-215)をご利用下さい。<br/>
    これは任意であり、行為の如何によるサービスの違いはありません。<br/>
    メッセージへの個別返信はできませんが、励みになります。<br/>
    <img width="400" src="/infinity/association.png" style="max-width: 100%;">`,
      actions: [
        {
          title: 'OK',
          color: 'info',
          action: () => {},
        },
      ],
    }
    shortcutInformation: Information = {
      title: 'ショートカットキー一覧',
      content: `
    <b>・ブラウザ</b><br/>
    マップ選択 - 「4」、「5」、「6」、「7」、「8」<br/>
    フロア進む - 「Shift」+「→」<br/>
    フロア戻る - 「Shift」+「←」<br/>
    全クリア - 「Delete」→「Enter」（キャンセル - 「Esc」）<br/>
    コマンド - 「Shift」+「1」、「2」…<br/>
    タイマー開始/リセット - 「Shift」+「C」（CooltimeのC）<br/>
    キャプ(β) - 「Shift」+「P」（PrintのP）<br/>
    <b>・アプリ</b><br/>
    マップ選択 - 「Alt」+「Shift」+「A」、「S」、「D」、「F」、「G」<br/>
    フロア進む - 「Alt」+「Shift」+「→」<br/>
    フロア戻る - 「Alt」+「Shift」+「←」<br/>
    全クリア - 「Alt」+「Shift」+「Delete」（確認がないので注意）<br/>
    コマンド - 「Alt」+「Shift」+「1」、「2」...<br/>
    タイマー開始 - 「Alt」+「Shift」+「C」（ブラウザ版で同名で参加済みの場合のみ）<br/>
    <b>※Alt+ShiftはIMEの入力言語切替SCとダブっています。必要に応じてそちらの割当を変更してください。</b>`,
      actions: [
        {
          title: 'OK',
          color: 'info',
          action: () => {},
        },
      ],
    }
    get information(): Information | null {
      return this.informations[0]
    }
    get description(): Information | null {
      return this.descriptions[0]
    }
    nextInformation() {
      if (0 < this.informations.length) {
        this.informations.splice(0, 1)
      }
      if (0 === this.informations.length) {
        this.infoDialog = false
      }
    }
    nextDescription() {
      if (0 < this.descriptions.length) {
        this.descriptions.splice(0, 1)
      }
      if (0 === this.descriptions.length) {
        this.descDialog = false
      }
    }
    get danger(): boolean {
      return this.dangerTreasure || this.leverGuard
    }
    get dangerTreasure(): boolean {
      return (
        !this.sortedTreasures[0].checked &&
        this.sortedTreasures[0].info.endsWith(this.floor + 'F')
      )
    }
    yomiage = false
    speech(text: string) {
      if (this.yomiage) {
        const speeker = new SpeechSynthesisUtterance()
        speeker.lang = 'ja-JP'
        speeker.text = text
        speeker.rate = 1
        window.speechSynthesis.speak(speeker)
      }
    }
    nazori = true
    palette = false
    renderKey = 1
    tooltip = false
    hightooltip = false
    sctooltip = false
    joined = false
    dialog = false
    resetDialog = false
    resetTreasureDialog = false
    resetSearchDialog = false
    entryDialog = false
    detourRoom: { row: number; col: number } | null = null
    get treasureRoom(): { row: number; col: number } {
      return this.shortcut && this.detourRoom
        ? this.detourRoom
        : { row: 0, col: 0 }
    }
    previewWps: number[][] = [
      [6, 21, 30, 46],
      [1, 20, 30, 40, 41],
      [1, 10, 21, 30, 41, 50],
      [1, 6, 10, 30, 41, 46, 50],
      [1, 6, 10, 21, 30, 41, 46, 50],
    ]
    previewRoot: number | null = null
    joinWithEntry = false
    previewMapColors(wpIndex: number, row: number, col: number): string[] {
      let colors: string[] = []
      switch (wpIndex) {
        case 0:
          this.fourRoots.forEach((root) => {
            if (
              !!root.rooms.find((room) => room.row == row && room.col == col)
            ) {
              colors.push(root.color)
            }
          })
          break
        case 1:
          this.fiveRoots.forEach((root) => {
            if (
              !!root.rooms.find((room) => room.row == row && room.col == col)
            ) {
              colors.push(root.color)
            }
          })
          break
        case 2:
          this.sixRoots.forEach((root) => {
            if (
              !!root.rooms.find((room) => room.row == row && room.col == col)
            ) {
              colors.push(root.color)
            }
          })
          break
        case 3:
          this.sevenRoots.forEach((root) => {
            if (
              !!root.rooms.find((room) => room.row == row && room.col == col)
            ) {
              colors.push(root.color)
            }
          })
          break
        case 4:
          this.eightRoots.forEach((root) => {
            if (
              !!root.rooms.find((room) => room.row == row && room.col == col)
            ) {
              colors.push(root.color)
            }
          })
          break
      }
      return colors
        .filter((color) => {
          return (
            !this.previewRoot ||
            this.previewRoot === Number(color.replace('color', ''))
          )
        })
        .map(
          (color) => this.colors[Number(color.slice(-2).replace('r', '')) - 1],
        )
    }
    // room, pathway, wall
    previewObjectType(wpIndex: number, row: number, col: number): string {
      const mapStrings = [
        this.fourPreset,
        this.fivePreset,
        this.sixPreset,
        this.sevenPreset,
        this.eightPreset,
      ]
      const exists = mapStrings[wpIndex][(row - 1) * 9 + (col - 1)] == '1'
      const isRoom = (row - 1) % 2 == 0 && (col - 1) % 2 == 0
      if (exists) {
        return isRoom ? 'room' : 'pathway'
      } else {
        return 'wall'
      }
    }

    get wps(): number[] {
      switch (this.mapString) {
        case this.fourPreset:
          return [6, 21, 30, 46]
        case this.fivePreset:
          return [1, 20, 30, 40, 41]
        case this.sixPreset:
          return [1, 10, 21, 30, 41, 50]
        case this.sevenPreset:
          return [1, 6, 10, 30, 41, 46, 50]
        case this.eightPreset:
          return [1, 6, 10, 21, 30, 41, 46, 50]
        default:
          return [21, 30]
      }
    }
    rooms1: boolean[] = Array(10).fill(false)
    rooms2: boolean[] = Array(10).fill(false)
    rooms3: boolean[] = Array(10).fill(false)
    rooms4: boolean[] = Array(10).fill(false)
    rooms5: boolean[] = Array(10).fill(false)
    entries: {
      name: string
      updated: number
      cooltime: number
      root: number
    }[] = []
    treasures: boolean[] = Array(10).fill(false)
    treasureInfos: string[] = [
      '01~04F',
      '05~09F',
      '11~14F',
      '16~19F',
      '21~24F',
      '26~29F',
      '31~34F',
      '36~39F',
      '41~44F',
      '46~49F',
    ]
    get sortedTreasures(): { index: number; checked: boolean; info: string }[] {
      return this.treasures
        .slice()
        .map((treasure, index) => {
          return {
            index,
            checked: treasure,
            info: this.treasureInfos[index],
          }
        })
        .sort((t1, t2) => {
          const usedT1 =
            t1.index < Math.floor(this.floor / 5) ? 10 + t1.index : t1.index
          const usedT2 =
            t2.index < Math.floor(this.floor / 5) ? 10 + t2.index : t2.index
          return usedT1 - usedT2
        })
    }
    commands: Command[] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9].map((id) => {
      return {
        id,
        name: '',
        message: '',
        download: false,
        sheetName: '',
        sheetPass: '',
        leverGuardOn: false,
        leverGuardOff: false,
        shortcutOn: false,
        shortcutOff: false,
        foundTreasure: false,
        floors: [],
      }
    })
    commandDialog = false
    draftCommand: Command = {
      id: 0,
      name: '',
      message: '',
      download: false,
      sheetName: '',
      sheetPass: '',
      leverGuardOn: false,
      leverGuardOff: false,
      shortcutOn: false,
      shortcutOff: false,
      foundTreasure: false,
      floors: [],
    }
    commandSeed: string = ''
    commandLastTriggerdTime: number = 0
    leverGuard = false
    shortcut = false
    inShortcut(row: number, col: number): boolean {
      return !!this.shortcutRootWithWall.find(
        (room) => room.row === row && room.col === col,
      )
    }
    get shortcutRoot(): number[] | null | undefined {
      if (this.shortcut && !!this.detourRoom) {
        return (
          this.findTreasureAfterGoals(this.findRootRecursive([25]) || [], [
            this.roomNumber(this.detourRoom.row, this.detourRoom.col),
          ])?.map((r) => r % 100) || []
        )
      } else if (this.shortcut) {
        return this.findRootRecursive([25])
      } else {
        return null
      }
    }
    get shortcutRootWithWall(): { row: number; col: number }[] {
      if (!this.shortcutRoot) {
        return []
      } else {
        const rooms: { row: number; col: number }[] = []
        this.shortcutRoot.forEach((room) => {
          const row = (10 - ((room - 1) % 10)) * 2 - 1
          const col = Math.ceil(room / 10) * 2 - 1
          if (0 < rooms.length) {
            const lRow = rooms[rooms.length - 1].row
            const lCol = rooms[rooms.length - 1].col
            if (
              (Math.abs(lRow - row) === 2 || Math.abs(lCol - col) === 2) &&
              Math.abs(lRow - row + lCol - col) === 2
            ) {
              rooms.push({
                row: (lRow + row) / 2,
                col: (lCol + col) / 2,
              })
            }
          }
          rooms.push({ row, col })
        })
        return rooms
      }
    }
    findRootRecursive(rooms: number[]): number[] | null | undefined {
      if (48 < rooms.length) {
        return null
      }
      const now = rooms[rooms.length - 1]
      const nexts = this.nextRoots(now).filter((next) => !rooms.includes(next))
      const wp: number | undefined = nexts.find((next) =>
        this.wps.includes(next),
      )
      if (!!wp) {
        return [...rooms, wp]
      }
      return nexts
        .map((next) => {
          return this.findRootRecursive([...rooms, next])
        })
        .filter((log) => !!log)
        .sort((log1, log2) => {
          return this.rootWeight(log1) - this.rootWeight(log2)
        })[0]
    }
    findTreasureAfterGoals(
      passedRooms: number[],
      rooms: number[],
    ): number[] | null | undefined {
      if (passedRooms.length === 0) {
        return null
      }
      if (48 < rooms.length) {
        return null
      }
      const now = rooms[rooms.length - 1]
      const goals = [...this.wps, ...passedRooms]
      if (goals.includes(now)) {
        return [...passedRooms, ...rooms]
      }
      const nexts = this.nextRoots(now).filter((next) => !rooms.includes(next))
      const wp: number | undefined = nexts.find((next) => goals.includes(next))
      if (!!wp) {
        if (passedRooms.includes(wp)) {
          return [...passedRooms, ...rooms, wp + 100]
        } else {
          return [...passedRooms, ...rooms, wp]
        }
      }
      return nexts
        .map((next) => {
          return this.findTreasureAfterGoals(passedRooms, [...rooms, next])
        })
        .filter((log) => !!log)
        .sort((log1, log2) => {
          return this.rootWeight(log1) - this.rootWeight(log2)
        })[0]
    }
    findTreasureAndWPRecursive(
      rooms: number[],
      beforeTreasure: number[],
      treasure: number | null,
    ): number[] | null | undefined {
      if (98 < beforeTreasure.length + rooms.length) {
        return null
      }
      const now =
        0 < rooms.length
          ? rooms[rooms.length - 1]
          : beforeTreasure[beforeTreasure.length - 1]
      // 足元に宝
      if (treasure === now) {
        return this.findTreasureAndWPRecursive(rooms, beforeTreasure, null)
      }
      const nexts = this.nextRoots(now).filter(
        (next) =>
          !rooms.includes(next) &&
          (!treasure || !beforeTreasure.includes(next)),
      )
      const wp: number | undefined =
        nexts.find(
          (next) =>
            this.wps.includes(next) &&
            (beforeTreasure.includes(next) || rooms.includes(next)),
        ) || nexts.find((next) => this.wps.includes(next))
      const treasureRoom = nexts.find((next) => treasure === next)

      // 宝発見（済）かつWP発見
      if (!!wp) {
        if (!treasure || wp === treasureRoom) {
          const results: number[] = [...beforeTreasure, ...rooms, wp]
          const returns: number[] = []
          results.forEach((r) => {
            if (returns.includes(r)) {
              returns.push(r + 100)
            } else {
              returns.push(r)
            }
          })
          return returns
        }
      }
      // 未発見
      if (treasure && !treasureRoom) {
        return nexts
          .map((next) => {
            return this.findTreasureAndWPRecursive(
              [],
              [...beforeTreasure, next],
              treasure,
            )
          })
          .filter((log) => !!log)
          .sort((log1, log2) => {
            return this.rootWeight(log1) - this.rootWeight(log2)
          })[0]
        // 今発見
      } else if (treasure && treasureRoom) {
        return this.findTreasureAndWPRecursive(
          [treasureRoom],
          beforeTreasure,
          null,
        )
        // 発見済
      } else {
        return nexts
          .map((next) => {
            return this.findTreasureAndWPRecursive(
              [...rooms, next],
              beforeTreasure,
              treasure,
            )
          })
          .filter((log) => !!log)
          .sort((log1, log2) => {
            return this.rootWeight(log1) - this.rootWeight(log2)
          })[0]
      }
    }
    rootWeight(rooms: number[] | null | undefined): number {
      if (!rooms) {
        return 999
      } else {
        return rooms.reduce(
          (prev, current) => prev + this.roomWeight(current),
          0,
        )
      }
    }
    roomWeight(room: number): number {
      if ([1, 2, 3, 4, 6, 7, 8, 9].includes(room)) {
        return 1
      }
      if ([11, 12, 13, 14, 16, 17, 18, 19].includes(room)) {
        return 1.1
      }
      if ([21, 22, 23, 24, 26, 27, 28, 29].includes(room)) {
        return 1.2
      }
      if ([31, 32, 33, 34, 36, 37, 38, 39].includes(room)) {
        return 1.3
      }
      if ([41, 42, 43, 44, 46, 47, 48, 49].includes(room)) {
        return 1.4
      }
      if ([5, 10, 15, 20, 25, 35, 45].includes(room)) {
        return 2.5
      }
      if ([30, 40, 50].includes(room)) {
        return 3.5
      }
      return 0.2
    }
    nextRoots(roomWithPrefix: number): number[] {
      const room = roomWithPrefix % 100
      const nexts: number[] = []
      const row = (10 - ((room - 1) % 10)) * 2 - 1
      const col = Math.ceil(room / 10) * 2 - 1
      const map = this.mapString
      const ue: number | null =
        room % 10 != 0 && map[(row - 2) * 9 + col - 1] == '1' ? room + 1 : null
      const sita: number | null =
        room % 10 != 1 && map[row * 9 + col - 1] == '1' ? room - 1 : null
      const hidari: number | null =
        room > 10 && map[(row - 1) * 9 + col - 2] == '1' ? room - 10 : null
      const migi: number | null =
        room < 41 && map[(row - 1) * 9 + col] == '1' ? room + 10 : null
      if (sita) {
        nexts.push(sita)
      }
      if (hidari) {
        nexts.push(hidari)
      }
      if (migi) {
        nexts.push(migi)
      }
      if (ue) {
        nexts.push(ue)
      }
      return nexts
    }

    selectCommand(command: Command) {
      this.commandDialog = true
      const {
        id,
        name,
        message,
        download,
        sheetName,
        sheetPass,
        leverGuardOn,
        leverGuardOff,
        shortcutOn,
        shortcutOff,
        foundTreasure,
        floors,
      } = command
      this.draftCommand = {
        id,
        name,
        message,
        download,
        sheetName,
        sheetPass,
        leverGuardOn,
        leverGuardOff,
        shortcutOn,
        shortcutOff,
        foundTreasure: foundTreasure || false,
        floors,
      }
    }
    popDraftFloor() {
      this.draftCommand.floors.pop()
    }
    pushDraftFloor() {
      this.draftCommand.floors.push(0)
    }
    submitCommand() {
      this.commandDialog = false
      if (this.joined) {
        const {
          id,
          name,
          message,
          download,
          sheetName,
          sheetPass,
          leverGuardOn,
          leverGuardOff,
          shortcutOn,
          shortcutOff,
          foundTreasure,
          floors,
        } = this.draftCommand
        set(
          ref(
            this.db,
            `${this.partyName}/${this.password}/commands/${this.draftCommand.id}`,
          ),
          {
            id,
            name,
            message,
            download,
            sheetName,
            sheetPass,
            leverGuardOn,
            leverGuardOff,
            shortcutOn,
            shortcutOff,
            foundTreasure,
            floors: floors
              .filter((floor) => 0 < Number(floor) && Number(floor) <= 50)
              .join(','),
          },
        )
      }
    }
    dispatchCommand(id: number) {
      if (this.joined) {
        set(ref(this.db, `${this.partyName}/${this.password}/commandTrigger`), {
          seed: uuidv4(),
          id,
        })
      }
    }
    lastFired: number = 0
    fireCommands(floor: number) {
      window.speechSynthesis.cancel()
      this.speech(`${floor}階`)
      if (this.dangerTreasure) {
        this.speech('宝箱が見付かっていません')
      }
      if (this.fixedTime() < this.lastFired + 10000) {
        return
      }
      const fires = this.commands.filter((command) =>
        command.floors.includes(floor),
      )
      if (0 < fires.length) {
        this.lastFired = this.fixedTime()
        fires.forEach((command) => {
          this.callCommand(command.id)
        })
      }
    }
    callCommand(commandId: number) {
      const command = this.commands.find((co) => co.id === commandId)
      if (command) {
        const {
          message,
          download,
          sheetName,
          sheetPass,
          leverGuardOn,
          leverGuardOff,
          shortcutOn,
          shortcutOff,
          foundTreasure,
        } = command
        if (message) {
          this.speech(message)
        }
        if (download && 0 < sheetName.length && 1 < sheetPass.length) {
          get(child(ref(this.db), `${sheetName}/${sheetPass}/roots`))
            .then((snapshot) => {
              if (snapshot.exists()) {
                const allRoots = snapshot.val()
                if (
                  (this.joined,
                  allRoots.four &&
                    allRoots.five &&
                    allRoots.six &&
                    allRoots.seven &&
                    allRoots.eight)
                ) {
                  set(
                    ref(this.db, `${this.partyName}/${this.password}/roots`),
                    allRoots,
                  )
                  const rootNames: string[] = [
                    'four',
                    'five',
                    'six',
                    'seven',
                    'eight',
                  ]
                  rootNames.forEach((rootName: string) => {
                    const colors: string[] = Object.keys(allRoots[rootName])
                    const roots: Root[] = colors.map((color) => {
                      return {
                        color,
                        rooms: allRoots[rootName][color].rooms,
                      }
                    })
                    switch (rootName) {
                      case 'four':
                        this.fourRoots = roots
                        break
                      case 'five':
                        this.fiveRoots = roots
                        break
                      case 'six':
                        this.sixRoots = roots
                        break
                      case 'seven':
                        this.sevenRoots = roots
                        break
                      case 'eight':
                        this.eightRoots = roots
                        break
                    }
                  })
                }
              }
            })
            .catch((error) => {
              console.error(error)
            })
        }
        if (leverGuardOn) {
          this.leverGuardOn()
        }
        if (leverGuardOff) {
          this.leverGuardOff()
        }
        if (shortcutOn) {
          this.shortcutOn()
        }
        if (shortcutOff) {
          this.shortcutOff()
        }
        if (foundTreasure) {
          this.foundTreasure()
        }
      }
    }
    leverGuardOn() {
      if (this.joined) {
        set(ref(this.db, `${this.partyName}/${this.password}/leverGuard`), true)
      }
    }
    leverGuardOff() {
      if (this.joined) {
        set(
          ref(this.db, `${this.partyName}/${this.password}/leverGuard`),
          false,
        )
      }
    }
    shortcutOn() {
      if (this.joined) {
        set(ref(this.db, `${this.partyName}/${this.password}/shortcut`), true)
      }
    }
    shortcutOff() {
      if (this.joined) {
        set(ref(this.db, `${this.partyName}/${this.password}/shortcut`), false)
      }
    }
    foundTreasure() {
      if (0 < this.floor) {
        const tIndex = Math.floor(this.floor / 5)

        if (this.joined) {
          update(ref(this.db, `${this.partyName}/${this.password}/treasures`), {
            [tIndex]: true,
          })
        } else {
          this.treasures.splice(tIndex, 1, true)
        }
      }
    }
    clicking = false
    dragging = false
    paletteNumber = 1
    palettePrev() {
      if (1 < this.paletteNumber) {
        if (this.joined) {
          set(
            ref(this.db, `${this.partyName}/${this.password}/paletteNumber`),
            this.paletteNumber - 1,
          )
        } else {
          this.paletteNumber -= 1
        }
      }
    }
    paletteNext() {
      if (this.paletteNumber < 4) {
        if (this.joined) {
          set(
            ref(this.db, `${this.partyName}/${this.password}/paletteNumber`),
            this.paletteNumber + 1,
          )
        } else {
          this.paletteNumber += 1
        }
      }
    }
    get colors(): string[] {
      return [
        [
          '#8ab1df',
          '#c5d1f1',
          '#ff8888',
          '#ffcccc',
          '#dddd00',
          '#ffb74d',
          '#b0c48c',
          '#dae7bf',
          '#62CDA3',
          '#45A9B7',
          '#9191A1',
          '#CCA9E0',
        ],
        [
          '#85d1d5',
          '#85a1d5',
          '#736ba8',
          '#28348b',
          '#9191a1',
          '#cca9e0',
          '#cddc4f',
          '#8bbf66',
          '#fff100',
          '#ffcccc',
          '#bf6674',
          '#ff98f6',
        ],
        [
          '#34859d',
          '#8aaab3',
          '#aab4cd',
          '#455b96',
          '#9191a1',
          '#44a88b',
          '#5fa85c',
          '#e6ef41',
          '#efbf41',
          '#bb8b77',
          '#bb778f',
          '#ff8888',
        ],
        [
          '#b8dffe',
          '#78acd5',
          '#3d79a8',
          '#90d9d0',
          '#44a88b',
          '#9cca95',
          '#e6ef41',
          '#d5b072',
          '#ffb74d',
          '#d9849f',
          '#ffc8da',
          '#9c7d9d',
        ],
      ][this.paletteNumber - 1]
    }
    get textColor(): string[] {
      return this.colors.map(this.getFontColor)
    }
    getRGBForCalculateLuminance = (_color: number) => {
      const color = _color / 255
      if (color <= 0.03928) {
        return color / 12.92
      } else {
        return Math.pow((color + 0.055) / 1.055, 2.4)
      }
    }
    getRelativeLuminance = (color: RGB) => {
      const { red, green, blue } = color
      const R = this.getRGBForCalculateLuminance(red)
      const G = this.getRGBForCalculateLuminance(green)
      const B = this.getRGBForCalculateLuminance(blue)
      return 0.2126 * R + 0.7152 * G + 0.0722 * B
    }
    getContrastRatio = (color1: RGB, color2: RGB) => {
      const luminance1 = this.getRelativeLuminance(color1)
      const luminance2 = this.getRelativeLuminance(color2)
      const bright = Math.max(luminance1, luminance2)
      const dark = Math.min(luminance1, luminance2)
      return (bright + 0.05) / (dark + 0.05)
    }
    WHITE = { red: 255, green: 255, blue: 255 }
    BLACK = { red: 0, green: 0, blue: 0 }
    getFontColor = (stringColor: string) => {
      const color = {
        red: parseInt(stringColor.substring(1, 3), 16),
        green: parseInt(stringColor.substring(3, 5), 16),
        blue: parseInt(stringColor.substring(5, 7), 16),
      }
      const darkRatio = this.getContrastRatio(color, this.BLACK)
      const lightRatio = this.getContrastRatio(color, this.WHITE)
      return lightRatio < darkRatio ? 'black' : 'white'
    }
    penColor = ''
    get penNumber(): number | null {
      return this.penColor.length > 0
        ? Number(this.penColor.replace('color', ''))
        : null
    }
    get penColorCode(): string {
      return !!this.penNumber ? this.colors[this.penNumber - 1] : ''
    }
    setPen(colorNumber: number | null) {
      if (colorNumber !== null) {
        this.penColor = 'color' + colorNumber
      } else {
        this.penColor = ''
      }
    }
    clearPen(colorNumber: number) {
      const color = 'color' + colorNumber
      switch (this.mapString) {
        case this.fourPreset:
          if (this.joined) {
            update(
              ref(this.db, `${this.partyName}/${this.password}/roots/four`),
              { [color]: { rooms: [{ row: 0, col: 0 }] } },
            )
          } else {
            const fourIndex = this.fourRoots.findIndex(
              (root) => root.color == color,
            )
            if (fourIndex >= 0) {
              this.fourRoots.splice(fourIndex, 1)
            }
          }
          break
        case this.fivePreset:
          if (this.joined) {
            update(
              ref(this.db, `${this.partyName}/${this.password}/roots/five`),
              { [color]: { rooms: [{ row: 0, col: 0 }] } },
            )
          } else {
            const fiveIndex = this.fiveRoots.findIndex(
              (root) => root.color == color,
            )
            if (fiveIndex >= 0) {
              this.fiveRoots.splice(fiveIndex, 1)
            }
          }
          break
        case this.sixPreset:
          if (this.joined) {
            update(
              ref(this.db, `${this.partyName}/${this.password}/roots/six`),
              {
                [color]: { rooms: [{ row: 0, col: 0 }] },
              },
            )
          } else {
            const sixIndex = this.sixRoots.findIndex(
              (root) => root.color == color,
            )
            if (sixIndex >= 0) {
              this.sixRoots.splice(sixIndex, 1)
            }
          }
          break
        case this.sevenPreset:
          if (this.joined) {
            update(
              ref(this.db, `${this.partyName}/${this.password}/roots/seven`),
              { [color]: { rooms: [{ row: 0, col: 0 }] } },
            )
          } else {
            const sevenIndex = this.sevenRoots.findIndex(
              (root) => root.color == color,
            )
            if (sevenIndex >= 0) {
              this.sevenRoots.splice(sevenIndex, 1)
            }
          }
          break
        case this.eightPreset:
          if (this.joined) {
            update(
              ref(this.db, `${this.partyName}/${this.password}/roots/eight`),
              { [color]: { rooms: [{ row: 0, col: 0 }] } },
            )
          } else {
            const eightIndex = this.eightRoots.findIndex(
              (root) => root.color == color,
            )
            if (eightIndex >= 0) {
              this.eightRoots.splice(eightIndex, 1)
            }
          }
          break
      }
      this.penColor = ''
    }
    isNeighbor(
      row1: number,
      col1: number,
      row2: number,
      col2: number,
      map: string,
    ): boolean {
      const room1 = this.roomNumber(row1, col1)
      const room2 = this.roomNumber(row2, col2)
      if (room1 == room2) {
        return false
      }
      const diff = room1 - room2
      if (Math.abs(diff) != 1 && Math.abs(diff) != 10) {
        return false
      }
      const ue = room1 % 10 != 0 && diff == -1
      const sita = room1 % 10 != 1 && diff == 1
      const hidari = room1 > 10 && diff == 10
      const migi = room1 < 41 && diff == -10
      const topOpened = ue && map[(row1 - 2) * 9 + col1 - 1] == '1'
      const bottomOpened = sita && map[row1 * 9 + col1 - 1] == '1'
      const leftOpened = hidari && map[(row1 - 1) * 9 + col1 - 2] == '1'
      const rightOpened = migi && map[(row1 - 1) * 9 + col1] == '1'
      const result = topOpened || bottomOpened || leftOpened || rightOpened
      return result
    }
    draft: Room[] = []
    selectingRoom(row: number, col: number): number[] {
      let numbers: number[] = []
      if (this.draft.length > 1) {
        this.draft.forEach((dra, index) => {
          if (dra.row == row && dra.col == col) {
            numbers.push(Math.ceil((index + 1) / 2))
          }
        })
      } else if (this.reserves.length > 1) {
        this.reserves
          .filter(
            (elem, index, self) =>
              self.findIndex(
                (el) => el.row == elem.row && el.col == elem.col,
              ) === index,
          )
          .forEach((dra, index) => {
            if (dra.row == row && dra.col == col) {
              numbers.push(Math.ceil((index + 1) / 2))
            }
          })
      }
      return numbers
    }
    get mapType(): string {
      switch (this.mapString) {
        case this.fourPreset:
          return 'four'
        case this.fivePreset:
          return 'five'
        case this.sixPreset:
          return 'six'
        case this.sevenPreset:
          return 'seven'
        case this.eightPreset:
          return 'eight'
        default:
          return 'other'
      }
    }
    allSelectingRoom(row: number, col: number): string[] {
      let numbers: string[] = []
      this.allReserves.forEach((res) => {
        if (
          res.name != this.name &&
          !!res.mapReserves.find(
            (re) =>
              re.mapType == this.mapType &&
              !!re.rooms.find((ro) => ro.row == row && ro.col == col),
          )
        ) {
          numbers.push(res.name[0] ?? '私')
        }
      })
      return numbers
    }
    reservedRoom(row: number, col: number): boolean {
      return !!this.allReserves.find((res) =>
        res.mapReserves.find((ma) =>
          ma.rooms.find((ro) => ro.row == row && ro.col == col),
        ),
      )
    }
    allReserves: Reserve[] = []
    get myReserves(): MapReserve[] {
      const mine = this.allReserves.find((re) => re.name == this.name)
      if (!!mine) {
        return mine.mapReserves
      } else {
        return []
      }
    }
    get reserves(): Room[] {
      switch (this.mapString) {
        case this.fourPreset:
          const four = this.myReserves.find((mr) => mr.mapType == 'four')
          if (!!four) {
            return four.rooms
          } else {
            return []
          }
        case this.fivePreset:
          const five = this.myReserves.find((mr) => mr.mapType == 'five')
          if (!!five) {
            return five.rooms
          } else {
            return []
          }
        case this.sixPreset:
          const six = this.myReserves.find((mr) => mr.mapType == 'six')
          if (!!six) {
            return six.rooms
          } else {
            return []
          }
        case this.sevenPreset:
          const seven = this.myReserves.find((mr) => mr.mapType == 'seven')
          if (!!seven) {
            return seven.rooms
          } else {
            return []
          }
        case this.eightPreset:
          const eight = this.myReserves.find((mr) => mr.mapType == 'eight')
          if (!!eight) {
            return eight.rooms
          } else {
            return []
          }
        default:
          const other = this.myReserves.find((mr) => mr.mapType == 'other')
          if (!!other) {
            return other.rooms
          } else {
            return []
          }
      }
    }
    setMyReserve(reserve: MapReserve) {
      const userIndex = this.allReserves.findIndex((re) => re.name == this.name)
      if (userIndex >= 0) {
        const mapIndex = this.allReserves[userIndex].mapReserves.findIndex(
          (mr) => mr.mapType == reserve.mapType,
        )
        if (mapIndex >= 0) {
          this.allReserves[userIndex].mapReserves.splice(mapIndex, 1, reserve)
        } else {
          this.allReserves[userIndex].mapReserves.push(reserve)
        }
      } else {
        this.allReserves.push({ name: this.name, mapReserves: [reserve] })
      }
    }
    setReserves(roots: Room[]) {
      switch (this.mapString) {
        case this.fourPreset:
          const fourReserve: MapReserve = { mapType: 'four', rooms: roots }
          if (this.joined) {
            set(
              ref(
                this.db,
                `${this.partyName}/${this.password}/reserves/${this.name}/0`,
              ),
              fourReserve,
            )
          } else {
            this.setMyReserve(fourReserve)
          }
          break
        case this.fivePreset:
          const fiveReserve: MapReserve = { mapType: 'five', rooms: roots }
          if (this.joined) {
            set(
              ref(
                this.db,
                `${this.partyName}/${this.password}/reserves/${this.name}/1`,
              ),
              fiveReserve,
            )
          } else {
            this.setMyReserve(fiveReserve)
          }
          break
        case this.sixPreset:
          const sixReserve: MapReserve = { mapType: 'six', rooms: roots }
          if (this.joined) {
            set(
              ref(
                this.db,
                `${this.partyName}/${this.password}/reserves/${this.name}/2`,
              ),
              sixReserve,
            )
          } else {
            this.setMyReserve(sixReserve)
          }
          break
        case this.sevenPreset:
          const sevenReserve: MapReserve = { mapType: 'seven', rooms: roots }
          if (this.joined) {
            set(
              ref(
                this.db,
                `${this.partyName}/${this.password}/reserves/${this.name}/3`,
              ),
              sevenReserve,
            )
          } else {
            this.setMyReserve(sevenReserve)
          }
          break
        case this.eightPreset:
          const eightReserve: MapReserve = { mapType: 'eight', rooms: roots }
          if (this.joined) {
            set(
              ref(
                this.db,
                `${this.partyName}/${this.password}/reserves/${this.name}/4`,
              ),
              eightReserve,
            )
          } else {
            this.setMyReserve(eightReserve)
          }
          break
        default:
          const otherReserve: MapReserve = { mapType: 'other', rooms: roots }
          if (this.joined) {
            set(
              ref(
                this.db,
                `${this.partyName}/${this.password}/reserves/${this.name}/5`,
              ),
              otherReserve,
            )
          } else {
            this.setMyReserve(otherReserve)
          }
          break
      }
      if (
        this.joined &&
        !!this.entries.find((entry) => entry.name == this.name)
      ) {
        update(
          ref(
            this.db,
            `${this.partyName}/${this.password}/entries/${this.name}`,
          ),
          { updated: serverTimestamp() || new Date().getTime() },
        )
      }
    }
    fourRoots: Root[] = []
    fiveRoots: Root[] = []
    sixRoots: Root[] = []
    sevenRoots: Root[] = []
    eightRoots: Root[] = []
    mapColors(row: number, col: number): string[] {
      let colors: string[] = []
      switch (this.mapString) {
        case this.fourPreset:
          this.fourRoots.forEach((root) => {
            if (
              !!root.rooms.find((room) => room.row == row && room.col == col)
            ) {
              colors.push(root.color)
            }
          })
          break
        case this.fivePreset:
          this.fiveRoots.forEach((root) => {
            if (
              !!root.rooms.find((room) => room.row == row && room.col == col)
            ) {
              colors.push(root.color)
            }
          })
          break
        case this.sixPreset:
          this.sixRoots.forEach((root) => {
            if (
              !!root.rooms.find((room) => room.row == row && room.col == col)
            ) {
              colors.push(root.color)
            }
          })
          break
        case this.sevenPreset:
          this.sevenRoots.forEach((root) => {
            if (
              !!root.rooms.find((room) => room.row == row && room.col == col)
            ) {
              colors.push(root.color)
            }
          })
          break
        case this.eightPreset:
          this.eightRoots.forEach((root) => {
            if (
              !!root.rooms.find((room) => room.row == row && room.col == col)
            ) {
              colors.push(root.color)
            }
          })
          break
      }
      return colors
        .filter((color) => {
          if (this.entryRootDialog) {
            if (!!this.selectedEntryRoot) {
              return color === 'color' + this.selectedEntryRoot
            } else {
              return true
            }
          }
          return (
            this.rootVisibility ||
            !this.entriedColor ||
            this.entriedColor === color
          )
        })
        .map(
          (color) => this.colors[Number(color.slice(-2).replace('r', '')) - 1],
        )
    }
    get entriedColor(): string | null {
      const root = this.entries.find((ent) => ent.name === this.name)?.root
      if (!root) {
        return null
      } else {
        return 'color' + root
      }
    }
    setLastTouched(row: number, col: number) {
      this.lastEntered = { row, col }
      this.$nextTick(function () {
        this.top = document.getElementById(`row${row - 2}col${col}`)
        this.bottom = document.getElementById(`row${row + 2}col${col}`)
        this.left = document.getElementById(`row${row}col${col - 2}`)
        this.right = document.getElementById(`row${row}col${col + 2}`)
      })
    }
    onDrag(row: number, col: number, e: any) {
      if (!this.nazori) {
        return
      }
      if (this.objectType(row, col) != 'room') {
        return
      }
      this.clicking = true
      this.draft = [{ row, col }]
      if (e) {
        this.setLastTouched(row, col)
      }
    }
    onMove() {
      if (!this.nazori) {
        return
      }
      if (this.clicking) {
        this.dragging = true
      }
    }
    lastEntered: { row: number; col: number } = { row: 0, col: 0 }
    top: HTMLElement | null = null
    bottom: HTMLElement | null = null
    left: HTMLElement | null = null
    right: HTMLElement | null = null
    mouseX = 0
    mouseY = 0
    scrollX = 0
    scrollY = 0
    setScroll() {
      this.scrollX = window.scrollX
      this.scrollY = window.scrollY
    }
    get onNeighbor(): string {
      const tRect = this.top?.getBoundingClientRect()
      const relativeX = this.mouseX - this.scrollX
      const relativeY = this.mouseY - this.scrollY
      if (
        !!tRect &&
        tRect.top < relativeY &&
        relativeY < tRect.bottom &&
        tRect.left < relativeX &&
        relativeX < tRect.right
      ) {
        return 'top'
      }
      const bRect = this.bottom?.getBoundingClientRect()
      if (
        !!bRect &&
        bRect.top < relativeY &&
        relativeY < bRect.bottom &&
        bRect.left < relativeX &&
        relativeX < bRect.right
      ) {
        return 'bottom'
      }
      const lRect = this.left?.getBoundingClientRect()
      if (
        !!lRect &&
        lRect.top < relativeY &&
        relativeY < lRect.bottom &&
        lRect.left < relativeX &&
        relativeX < lRect.right
      ) {
        return 'left'
      }
      const rRect = this.right?.getBoundingClientRect()
      if (
        !!rRect &&
        rRect.top < relativeY &&
        relativeY < rRect.bottom &&
        rRect.left < relativeX &&
        relativeX < rRect.right
      ) {
        return 'right'
      }
      return 'none'
    }
    onTouchMove(row: number, col: number, e: any) {
      if (!this.nazori) {
        return
      }
      if (this.clicking) {
        this.dragging = true
        switch (this.onNeighbor) {
          case 'none':
            break
          case 'top':
            this.mouseEnter(this.lastEntered.row - 2, this.lastEntered.col, e)
            break
          case 'bottom':
            this.mouseEnter(this.lastEntered.row + 2, this.lastEntered.col, e)
            break
          case 'left':
            this.mouseEnter(this.lastEntered.row, this.lastEntered.col - 2, e)
            break
          case 'right':
            this.mouseEnter(this.lastEntered.row, this.lastEntered.col + 2, e)
            break
        }
      }
      if (e) {
        this.mouseX = e.touches[0]?.pageX ?? 0
        this.mouseY = e.touches[0]?.pageY ?? 0
        if (e.cancelable) {
          e.preventDefault()
        }
      }
    }
    offDrag() {
      this.clicking = false
      this.dragging = false
      if (this.draft.length > 1) {
        if (this.penColor.length > 0) {
          switch (this.mapString) {
            case this.fourPreset:
              if (this.joined) {
                update(
                  ref(this.db, `${this.partyName}/${this.password}/roots/four`),
                  { [this.penColor]: { rooms: this.draft } },
                )
              } else {
                const fourColorIndex = this.fourRoots.findIndex(
                  (root) => root.color == this.penColor,
                )
                if (fourColorIndex >= 0) {
                  this.fourRoots.splice(fourColorIndex, 1, {
                    color: this.penColor,
                    rooms: this.draft,
                  })
                } else {
                  this.fourRoots.push({
                    color: this.penColor,
                    rooms: this.draft,
                  })
                }
              }
              break
            case this.fivePreset:
              if (this.joined) {
                update(
                  ref(this.db, `${this.partyName}/${this.password}/roots/five`),
                  { [this.penColor]: { rooms: this.draft } },
                )
              } else {
                const fiveColorIndex = this.fiveRoots.findIndex(
                  (root) => root.color == this.penColor,
                )
                if (fiveColorIndex >= 0) {
                  this.fiveRoots.splice(fiveColorIndex, 1, {
                    color: this.penColor,
                    rooms: this.draft,
                  })
                } else {
                  this.fiveRoots.push({
                    color: this.penColor,
                    rooms: this.draft,
                  })
                }
              }
              break
            case this.sixPreset:
              if (this.joined) {
                update(
                  ref(this.db, `${this.partyName}/${this.password}/roots/six`),
                  { [this.penColor]: { rooms: this.draft } },
                )
              } else {
                const sixColorIndex = this.sixRoots.findIndex(
                  (root) => root.color == this.penColor,
                )
                if (sixColorIndex >= 0) {
                  this.sixRoots.splice(sixColorIndex, 1, {
                    color: this.penColor,
                    rooms: this.draft,
                  })
                } else {
                  this.sixRoots.push({
                    color: this.penColor,
                    rooms: this.draft,
                  })
                }
              }
              break
            case this.sevenPreset:
              if (this.joined) {
                update(
                  ref(
                    this.db,
                    `${this.partyName}/${this.password}/roots/seven`,
                  ),
                  { [this.penColor]: { rooms: this.draft } },
                )
              } else {
                const sevenColorIndex = this.sevenRoots.findIndex(
                  (root) => root.color == this.penColor,
                )
                if (sevenColorIndex >= 0) {
                  this.sevenRoots.splice(sevenColorIndex, 1, {
                    color: this.penColor,
                    rooms: this.draft,
                  })
                } else {
                  this.sevenRoots.push({
                    color: this.penColor,
                    rooms: this.draft,
                  })
                }
              }
              break
            case this.eightPreset:
              if (this.joined) {
                update(
                  ref(
                    this.db,
                    `${this.partyName}/${this.password}/roots/eight`,
                  ),
                  { [this.penColor]: { rooms: this.draft } },
                )
              } else {
                const eightColorIndex = this.eightRoots.findIndex(
                  (root) => root.color == this.penColor,
                )
                if (eightColorIndex >= 0) {
                  this.eightRoots.splice(eightColorIndex, 1, {
                    color: this.penColor,
                    rooms: this.draft,
                  })
                } else {
                  this.eightRoots.push({
                    color: this.penColor,
                    rooms: this.draft,
                  })
                }
              }
              break
          }
        } else {
          this.setReserves(this.draft)
        }
      }
      this.draft = []
    }
    mouseEnter(row: number, col: number, e: any) {
      if (this.clicking) {
        if (this.draft.length > 0) {
          const prev = this.draft[this.draft.length - 1]
          if (this.isNeighbor(prev.row, prev.col, row, col, this.mapString)) {
            this.draft.push({
              row: (row + prev.row) / 2,
              col: (col + prev.col) / 2,
            })
            this.draft.push({ row, col })
            if (e) {
              this.setLastTouched(row, col)
            }
          }
        } else {
          this.draft = [{ row, col }]
        }
      }
      if (e && e.cancelable) {
        e.preventDefault()
      }
    }
    entryRootDialog = false
    selectedEntryName: string | null = null
    selectedEntryRoot: number | null = null
    entry() {
      this.selectedEntryName = this.name
      this.selectedEntryRoot = null
      this.entryRootDialog = true
    }
    entryWithRoot() {
      if (this.joined && this.selectedEntryName) {
        update(
          ref(
            this.db,
            `${this.partyName}/${this.password}/entries/${this.selectedEntryName}`,
          ),
          { root: this.selectedEntryRoot || 0 },
        )
      }
      if (this.selectedEntryName === this.name) {
        this.submitRootVisibility()
      }
      this.entryRootDialog = false
    }
    editEntry(player: Entry) {
      this.selectedEntryName = player.name
      this.selectedEntryRoot = player.root || null
      this.entryRootDialog = true
    }
    playerColor(root: number | null): string {
      if (!!root) {
        return this.colors[root - 1]
      } else {
        return 'gray'
      }
    }
    disEntry(name: string) {
      if (this.joined) {
        set(
          ref(this.db, `${this.partyName}/${this.password}/entries/${name}`),
          {},
        )
      }
    }
    startCooltime() {
      if (this.joined) {
        update(
          ref(
            this.db,
            `${this.partyName}/${this.password}/entries/${this.name}`,
          ),
          {
            cooltime: this.cooling
              ? 0
              : serverTimestamp() || new Date().getTime(),
          },
        )
      }
    }
    calcCooltime(lastUsedAt: number): string {
      const diff = this.fixedTime() - lastUsedAt
      if (diff < 1000 * 60 * 5) {
        return String(Math.min(300, 60 * 5 - Math.floor(diff / 1000))) + '秒'
      } else {
        return 'OK'
      }
    }
    get entering(): boolean {
      return 0 <= this.entries.findIndex((entry) => entry.name == this.name)
    }
    get cooling(): boolean {
      const renderKey = this.renderKey
      const entryIndex = this.entries.findIndex(
        (entry) => entry.name == this.name,
      )
      if (entryIndex >= 0) {
        return (
          this.entries[entryIndex].cooltime + 1000 * 54 * 5 > this.fixedTime()
        )
      } else {
        return false
      }
    }
    checkAll() {
      if (this.joined) {
        const mapObject1: any = {}
        const mapObject2: any = {}
        const mapObject3: any = {}
        const mapObject4: any = {}
        const mapObject5: any = {}
        this.reserves.forEach((room) => {
          const rowNumber = 9 - Math.floor(room.row / 2)
          const colNumber = 1 + Math.floor(room.col / 2)
          switch (colNumber) {
            case 1:
              mapObject1[rowNumber] = true
              break
            case 2:
              mapObject2[rowNumber] = true
              break
            case 3:
              mapObject3[rowNumber] = true
              break
            case 4:
              mapObject4[rowNumber] = true
              break
            case 5:
              mapObject5[rowNumber] = true
              break
          }
        })
        update(
          ref(this.db, `${this.partyName}/${this.password}/rooms1`),
          mapObject1,
        )
        update(
          ref(this.db, `${this.partyName}/${this.password}/rooms2`),
          mapObject2,
        )
        update(
          ref(this.db, `${this.partyName}/${this.password}/rooms3`),
          mapObject3,
        )
        update(
          ref(this.db, `${this.partyName}/${this.password}/rooms4`),
          mapObject4,
        )
        update(
          ref(this.db, `${this.partyName}/${this.password}/rooms5`),
          mapObject5,
        )
      } else {
        this.$nextTick(function () {
          this.reserves.forEach((room) => {
            const rowNumber = 9 - Math.floor(room.row / 2)
            const colNumber = 1 + Math.floor(room.col / 2)
            const checkBox: any = document.getElementById(
              'roomChecker' + this.roomNumber(room.row, room.col),
            )
            if (!checkBox) {
              return
            }
            checkBox.checked = true
            switch (colNumber) {
              case 1:
                this.rooms1[rowNumber] = true
                break
              case 2:
                this.rooms2[rowNumber] = true
                break
              case 3:
                this.rooms3[rowNumber] = true
                break
              case 4:
                this.rooms4[rowNumber] = true
                break
              case 5:
                this.rooms5[rowNumber] = true
                break
            }
          })
          this.rooms1 = this.rooms1
          this.rooms2 = this.rooms2
          this.rooms3 = this.rooms3
          this.rooms4 = this.rooms4
          this.rooms5 = this.rooms5
        })
      }
    }
    checkNext() {
      const nextRoom = this.reserves.find((room) => {
        return !this.isCheckedRoom(room.row, room.col)
      })
      if (!nextRoom) {
        return
      }
      const rowNumber = 9 - Math.floor(nextRoom.row / 2)
      const colNumber = 1 + Math.floor(nextRoom.col / 2)
      if (this.joined) {
        update(
          ref(this.db, `${this.partyName}/${this.password}/rooms${colNumber}`),
          { [rowNumber]: true },
        )
      } else {
        this.$nextTick(function () {
          const checkBox: any = document.getElementById(
            'roomChecker' + this.roomNumber(nextRoom.row, nextRoom.col),
          )
          if (!checkBox) {
            return
          }
          checkBox.checked = true
        })
        switch (colNumber) {
          case 1:
            this.rooms1.splice(rowNumber, 1, true)
            break
          case 2:
            this.rooms2.splice(rowNumber, 1, true)
            break
          case 3:
            this.rooms3.splice(rowNumber, 1, true)
            break
          case 4:
            this.rooms4.splice(rowNumber, 1, true)
            break
          case 5:
            this.rooms5.splice(rowNumber, 1, true)
            break
        }
      }
    }
    checkRoom(row: number, col: number) {
      const checked = this.isCheckedRoom(row, col)
      const rowNumber = 9 - Math.floor(row / 2)
      const colNumber = 1 + Math.floor(col / 2)
      if (this.joined) {
        if (this.shortcut) {
          if (
            !!this.detourRoom &&
            this.detourRoom.row === row &&
            this.detourRoom.col === col
          ) {
            update(
              ref(this.db, `${this.partyName}/${this.password}/detourRoom`),
              { row: 0, col: 0 },
            )
          } else {
            update(
              ref(this.db, `${this.partyName}/${this.password}/detourRoom`),
              { row, col },
            )
          }
        } else {
          update(
            ref(
              this.db,
              `${this.partyName}/${this.password}/rooms${colNumber}`,
            ),
            { [rowNumber]: !checked },
          )
        }
      } else {
        this.$nextTick(function () {
          const checkBox: any = document.getElementById(
            'roomChecker' + this.roomNumber(row, col),
          )
          if (!checkBox) {
            return
          }
          checkBox.checked = !checked
        })
        switch (colNumber) {
          case 1:
            this.rooms1.splice(rowNumber, 1, !checked)
            break
          case 2:
            this.rooms2.splice(rowNumber, 1, !checked)
            break
          case 3:
            this.rooms3.splice(rowNumber, 1, !checked)
            break
          case 4:
            this.rooms4.splice(rowNumber, 1, !checked)
            break
          case 5:
            this.rooms5.splice(rowNumber, 1, !checked)
            break
        }
      }
    }
    isCheckedRoom(row: number, col: number): boolean {
      const rowNumber = 9 - Math.floor(row / 2)
      const colNumber = 1 + Math.floor(col / 2)
      let checked = false
      switch (colNumber) {
        case 1:
          checked = this.rooms1[rowNumber]
          break
        case 2:
          checked = this.rooms2[rowNumber]
          break
        case 3:
          checked = this.rooms3[rowNumber]
          break
        case 4:
          checked = this.rooms4[rowNumber]
          break
        case 5:
          checked = this.rooms5[rowNumber]
          break
      }
      return checked
    }
    isRecent(time: number): boolean {
      return time + 1000 * 30 > this.fixedTime()
    }
    toggleTreasure(index: number, checked: boolean) {
      if (this.joined) {
        update(ref(this.db, `${this.partyName}/${this.password}/treasures`), {
          [index]: !checked,
        })
      } else {
        this.treasures.splice(index, 1, !checked)
      }
    }
    heartbeat: any
    sendHeartbeat() {
      this.renderKey += 1
      if (this.joined) {
        update(
          ref(this.db, `${this.partyName}/${this.password}/users/${this.name}`),
          {
            joined: serverTimestamp() || new Date().getTime(),
          },
        )
        const oldUser = this.users.find(
          (user) => user.joined + 1000 * 60 * 60 * 24 < this.fixedTime(),
        )
        if (oldUser) {
          set(
            ref(
              this.db,
              `${this.partyName}/${this.password}/users/${oldUser.name}`,
            ),
            {},
          )
          set(
            ref(
              this.db,
              `${this.partyName}/${this.password}/entries/${oldUser.name}`,
            ),
            {},
          )
        }
      }
    }
    db: Database = getDatabase()
    partyName = ''
    password = ''
    name = ''
    sheetId = ''
    users: {
      name: string
      joined: number
    }[] = []
    rules1: ((value: any) => void)[] = [
      (value) => !!value || '必須です',
      (value) => (value && value.length >= 1) || '1文字以上入力してください',
    ]
    rules2: ((value: any) => void)[] = [
      (value) => !!value || '必須です',
      (value) => (value && value.length >= 2) || '2文字以上入力してください',
    ]
    rules3: ((value: any) => void)[] = [
      (value) => !!value || '必須です',
      (value) => (value && value.length >= 3) || '3文字以上入力してください',
    ]
    lastKeyTime: number = this.fixedTime()
    floor = 0
    floorPrev() {
      if (1 < this.floor) {
        if (this.joined) {
          set(
            ref(this.db, `${this.partyName}/${this.password}/floor`),
            this.floor - 1,
          )
        } else {
          this.floor -= 1
        }
      }
    }
    floorNext() {
      if (this.floor < 50) {
        if (this.joined) {
          set(
            ref(this.db, `${this.partyName}/${this.password}/floor`),
            this.floor + 1,
          )
        } else {
          this.floor += 1
        }
      }
    }
    resetDive() {
      if (this.joined) {
        set(ref(this.db, `${this.partyName}/${this.password}/floor`), 0)
        set(
          ref(this.db, `${this.partyName}/${this.password}/treasures`),
          Array(10).fill(false),
        )
      } else {
        this.floor = 0
        this.treasures = Array(10).fill(false)
      }
      this.resetSearchDialog = false
    }
    keypress(e: any) {
      if (
        this.infoDialog ||
        this.dialog ||
        this.entryDialog ||
        this.resetDialog ||
        this.commandDialog ||
        this.entryRootDialog ||
        this.resetSearchDialog
      ) {
        return
      }
      if (this.fixedTime() < this.lastKeyTime + 300) {
        return
      }
      this.lastKeyTime = this.fixedTime()
      if (!e.shiftKey) {
        switch (e.key) {
          case '4':
            this.four()
            break
          case '5':
            this.five()
            break
          case '6':
            this.six()
            break
          case '7':
            this.seven()
            break
          case '8':
            this.eight()
            break
        }
      } else if (
        [1, 2, 3, 4, 5, 6, 7, 8, 9].includes(Number(e.code.slice(-1)))
      ) {
        this.dispatchCommand((Number(e.code.slice(-1)) + 9) % 10)
      } else if (e.key === 'C') {
        this.startCooltime()
      } else if (e.key === 'P') {
        this.capture()
      }
    }
    keyup(e: any) {
      if (this.dialog && e.key === 'Enter') {
        this.clear()
      }
      if (
        this.entryDialog ||
        this.resetDialog ||
        this.commandDialog ||
        this.entryRootDialog ||
        this.resetSearchDialog
      ) {
        return
      }
      if (this.fixedTime() < this.lastKeyTime + 300) {
        return
      }
      this.lastKeyTime = this.fixedTime()
      if (e.shiftKey && e.code === 'ArrowLeft') {
        this.floorPrev()
      } else if (e.shiftKey && e.code === 'ArrowRight') {
        this.floorNext()
      } else if (e.key === 'Delete') {
        if (!this.dialog) {
          this.dialog = true
        }
      } else if (Number(e.key.slice(-1)) === 0 && e.shiftKey) {
        this.dispatchCommand(9)
      }
    }
    private mounted() {
      document.addEventListener('keypress', this.keypress)
      document.addEventListener('keyup', this.keyup)
      if (
        typeof this.$route.query.id === 'string' &&
        this.$route.query.id.length > 0
      ) {
        const dbRef = ref(this.db)
        get(child(dbRef, `uuid/${this.$route.query.id}`))
          .then((snapshot) => {
            this.joined = false
            if (snapshot.exists()) {
              this.partyName = snapshot.val().partyName
              this.password = snapshot.val().password
              this.sheetId = this.$route.query.id as string
              this.routeView = true
              this.subscribeRoots()
            } else {
              alert('このURLに該当するシートが見付かりませんでした。')
            }
          })
          .catch((error) => {
            this.joined = false
            console.error(error)
          })
      } else {
        this.joined = false
      }
      const cookie = Cookies.get('infinitynazori')
      if (cookie) {
        this.nazori = cookie != 'nazorioff'
      }
      const yomiageCookie = Cookies.get('infinityyomiage')
      this.yomiage = yomiageCookie == 'yomiageon'
      if (!yomiageCookie) {
        this.toggleYomiage()
      }
      const rootVisibilityCookie = Cookies.get('infinityRootVisibility')
      if (rootVisibilityCookie) {
        this.rootVisibility = rootVisibilityCookie !== 'hidden'
      }
      this.$nuxt.$on('textAdded', this.textAdded)
      const rows: number[] = [
        0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18,
      ]
      this.mapString = ''
      rows.forEach((rowNumber: number) => {
        if (rowNumber % 2 == 0) {
          this.mapString += '101010101'
        } else {
          this.mapString += '000000000'
        }
      })
      this.heartbeat = setInterval(this.sendHeartbeat, 10000)
      this.cooltimeReload = setInterval(this.reloadEntry, 1000)
      window.addEventListener('scroll', this.setScroll)
      this.setScroll()
    }
    cooltimeReload: any
    playerWithCooltime = 1
    reloadEntry() {
      this.playerWithCooltime += 1
    }
    resetReserves() {
      set(ref(this.db, `${this.partyName}/${this.password}/reserves`), {})
    }
    resetRoots() {
      set(ref(this.db, `${this.partyName}/${this.password}/roots`), {
        four: {
          color1: { rooms: [{ row: 0, col: 0 }] },
          color2: { rooms: [{ row: 0, col: 0 }] },
          color3: { rooms: [{ row: 0, col: 0 }] },
          color4: { rooms: [{ row: 0, col: 0 }] },
          color5: { rooms: [{ row: 0, col: 0 }] },
          color6: { rooms: [{ row: 0, col: 0 }] },
          color7: { rooms: [{ row: 0, col: 0 }] },
          color8: { rooms: [{ row: 0, col: 0 }] },
          color9: { rooms: [{ row: 0, col: 0 }] },
          color10: { rooms: [{ row: 0, col: 0 }] },
          color11: { rooms: [{ row: 0, col: 0 }] },
          color12: { rooms: [{ row: 0, col: 0 }] },
        },
        five: {
          color1: { rooms: [{ row: 0, col: 0 }] },
          color2: { rooms: [{ row: 0, col: 0 }] },
          color3: { rooms: [{ row: 0, col: 0 }] },
          color4: { rooms: [{ row: 0, col: 0 }] },
          color5: { rooms: [{ row: 0, col: 0 }] },
          color6: { rooms: [{ row: 0, col: 0 }] },
          color7: { rooms: [{ row: 0, col: 0 }] },
          color8: { rooms: [{ row: 0, col: 0 }] },
          color9: { rooms: [{ row: 0, col: 0 }] },
          color10: { rooms: [{ row: 0, col: 0 }] },
          color11: { rooms: [{ row: 0, col: 0 }] },
          color12: { rooms: [{ row: 0, col: 0 }] },
        },
        six: {
          color1: { rooms: [{ row: 0, col: 0 }] },
          color2: { rooms: [{ row: 0, col: 0 }] },
          color3: { rooms: [{ row: 0, col: 0 }] },
          color4: { rooms: [{ row: 0, col: 0 }] },
          color5: { rooms: [{ row: 0, col: 0 }] },
          color6: { rooms: [{ row: 0, col: 0 }] },
          color7: { rooms: [{ row: 0, col: 0 }] },
          color8: { rooms: [{ row: 0, col: 0 }] },
          color9: { rooms: [{ row: 0, col: 0 }] },
          color10: { rooms: [{ row: 0, col: 0 }] },
          color11: { rooms: [{ row: 0, col: 0 }] },
          color12: { rooms: [{ row: 0, col: 0 }] },
        },
        seven: {
          color1: { rooms: [{ row: 0, col: 0 }] },
          color2: { rooms: [{ row: 0, col: 0 }] },
          color3: { rooms: [{ row: 0, col: 0 }] },
          color4: { rooms: [{ row: 0, col: 0 }] },
          color5: { rooms: [{ row: 0, col: 0 }] },
          color6: { rooms: [{ row: 0, col: 0 }] },
          color7: { rooms: [{ row: 0, col: 0 }] },
          color8: { rooms: [{ row: 0, col: 0 }] },
          color9: { rooms: [{ row: 0, col: 0 }] },
          color10: { rooms: [{ row: 0, col: 0 }] },
          color11: { rooms: [{ row: 0, col: 0 }] },
          color12: { rooms: [{ row: 0, col: 0 }] },
        },
        eight: {
          color1: { rooms: [{ row: 0, col: 0 }] },
          color2: { rooms: [{ row: 0, col: 0 }] },
          color3: { rooms: [{ row: 0, col: 0 }] },
          color4: { rooms: [{ row: 0, col: 0 }] },
          color5: { rooms: [{ row: 0, col: 0 }] },
          color6: { rooms: [{ row: 0, col: 0 }] },
          color7: { rooms: [{ row: 0, col: 0 }] },
          color8: { rooms: [{ row: 0, col: 0 }] },
          color9: { rooms: [{ row: 0, col: 0 }] },
          color10: { rooms: [{ row: 0, col: 0 }] },
          color11: { rooms: [{ row: 0, col: 0 }] },
          color12: { rooms: [{ row: 0, col: 0 }] },
        },
      })
    }
    resetEntries() {
      set(ref(this.db, `${this.partyName}/${this.password}/entries`), {})
    }
    resetUsers() {
      set(ref(this.db, `${this.partyName}/${this.password}/users`), {})
    }
    resetRooms() {
      set(
        ref(this.db, `${this.partyName}/${this.password}/rooms1`),
        this.rooms1,
      )
      set(
        ref(this.db, `${this.partyName}/${this.password}/rooms2`),
        this.rooms2,
      )
      set(
        ref(this.db, `${this.partyName}/${this.password}/rooms3`),
        this.rooms3,
      )
      set(
        ref(this.db, `${this.partyName}/${this.password}/rooms4`),
        this.rooms4,
      )
      set(
        ref(this.db, `${this.partyName}/${this.password}/rooms5`),
        this.rooms5,
      )
    }
    resetMap() {
      set(
        ref(this.db, `${this.partyName}/${this.password}/map`),
        this.fourPreset,
      )
    }
    rootsSubscribed = false
    subscribeRoots() {
      if (this.rootsSubscribed) {
        return
      }
      this.rootsSubscribed = true
      const fourRef = ref(
        this.db,
        `${this.partyName}/${this.password}/roots/four`,
      )
      onValue(fourRef, (snapshot) => {
        const data = snapshot.val()
        const colors = Object.keys(data)
        this.fourRoots = colors.map((color) => {
          return {
            color,
            rooms: data[color].rooms,
          }
        })
      })
      const fiveRef = ref(
        this.db,
        `${this.partyName}/${this.password}/roots/five`,
      )
      onValue(fiveRef, (snapshot) => {
        const data = snapshot.val()
        const colors = Object.keys(data)
        this.fiveRoots = colors.map((color) => {
          return {
            color,
            rooms: data[color].rooms,
          }
        })
      })
      const sixRef = ref(
        this.db,
        `${this.partyName}/${this.password}/roots/six`,
      )
      onValue(sixRef, (snapshot) => {
        const data = snapshot.val()
        const colors = Object.keys(data)
        this.sixRoots = colors.map((color) => {
          return {
            color,
            rooms: data[color].rooms,
          }
        })
      })
      const sevenRef = ref(
        this.db,
        `${this.partyName}/${this.password}/roots/seven`,
      )
      onValue(sevenRef, (snapshot) => {
        const data = snapshot.val()
        const colors = Object.keys(data)
        this.sevenRoots = colors.map((color) => {
          return {
            color,
            rooms: data[color].rooms,
          }
        })
      })
      const eightRef = ref(
        this.db,
        `${this.partyName}/${this.password}/roots/eight`,
      )
      onValue(eightRef, (snapshot) => {
        const data = snapshot.val()
        const colors = Object.keys(data)
        this.eightRoots = colors.map((color) => {
          return {
            color,
            rooms: data[color].rooms,
          }
        })
      })
      const paletteNumberRef = ref(
        this.db,
        `${this.partyName}/${this.password}/paletteNumber`,
      )
      this.paletteNumber = 1
      onValue(paletteNumberRef, (snapshot) => {
        const data: number = snapshot.val() || 1
        if ([1, 2].includes(data - this.paletteNumber)) {
          this.paletteNumber = data
        } else {
          this.paletteNumber = data
        }
      })
    }
    startListen() {
      const dbRef = ref(this.db)
      get(
        child(
          dbRef,
          `${this.partyName}/${this.password}/reserves/${this.name}`,
        ),
      )
        .then((snapshot) => {
          if (!snapshot.exists()) {
            set(
              ref(
                this.db,
                `${this.partyName}/${this.password}/reserves/${this.name}`,
              ),
              [
                { mapType: 'four', rooms: [{ row: 0, col: 0 }] },
                { mapType: 'five', rooms: [{ row: 0, col: 0 }] },
                { mapType: 'six', rooms: [{ row: 0, col: 0 }] },
                { mapType: 'seven', rooms: [{ row: 0, col: 0 }] },
                { mapType: 'eight', rooms: [{ row: 0, col: 0 }] },
                { mapType: 'other', rooms: [{ row: 0, col: 0 }] },
              ],
            )
          } else {
            const mapReserves: MapReserve[] | null = snapshot.val()
            let typeList: string[] = [
              'four',
              'five',
              'six',
              'seven',
              'eight',
              'other',
            ]
            if (
              mapReserves &&
              mapReserves.filter((re) => typeList.includes(re.mapType)).length <
                6
            ) {
              set(
                ref(
                  this.db,
                  `${this.partyName}/${this.password}/reserves/${this.name}`,
                ),
                [
                  { mapType: 'four', rooms: [{ row: 0, col: 0 }] },
                  { mapType: 'five', rooms: [{ row: 0, col: 0 }] },
                  { mapType: 'six', rooms: [{ row: 0, col: 0 }] },
                  { mapType: 'seven', rooms: [{ row: 0, col: 0 }] },
                  { mapType: 'eight', rooms: [{ row: 0, col: 0 }] },
                  { mapType: 'other', rooms: [{ row: 0, col: 0 }] },
                ],
              )
            }
          }
        })
        .catch((error) => {
          console.error(error)
        })
      get(child(dbRef, `${this.partyName}/${this.password}/roots`))
        .then((snapshot) => {
          if (!snapshot.exists()) {
            this.resetRoots()
          }
        })
        .catch((error) => {
          console.error(error)
        })
      const resetRef = ref(
        this.db,
        `${this.partyName}/${this.password}/resettrigger/reset`,
      )
      onValue(resetRef, (snapshot) => {
        const reset: boolean = snapshot.val()
        if (reset) {
          location.reload()
        }
      })
      const rooms1Ref = ref(
        this.db,
        `${this.partyName}/${this.password}/rooms1`,
      )
      onValue(rooms1Ref, (snapshot) => {
        const data: boolean[] = snapshot.val()
        this.rooms1 = data
      })
      const rooms2Ref = ref(
        this.db,
        `${this.partyName}/${this.password}/rooms2`,
      )
      onValue(rooms2Ref, (snapshot) => {
        const data: boolean[] = snapshot.val()
        this.rooms2 = data
      })
      const rooms3Ref = ref(
        this.db,
        `${this.partyName}/${this.password}/rooms3`,
      )
      onValue(rooms3Ref, (snapshot) => {
        const data: boolean[] = snapshot.val()
        this.rooms3 = data
      })
      const rooms4Ref = ref(
        this.db,
        `${this.partyName}/${this.password}/rooms4`,
      )
      onValue(rooms4Ref, (snapshot) => {
        const data: boolean[] = snapshot.val()
        this.rooms4 = data
      })
      const rooms5Ref = ref(
        this.db,
        `${this.partyName}/${this.password}/rooms5`,
      )
      onValue(rooms5Ref, (snapshot) => {
        const data: boolean[] = snapshot.val()
        this.rooms5 = data
      })
      const mapRef = ref(this.db, `${this.partyName}/${this.password}/map`)
      onValue(mapRef, (snapshot) => {
        const data: string = snapshot.val()
        if (this.mapShare) {
          this.mapString = data
        }
        this.clicking = false
        this.dragging = false
        this.draft = []
      })
      const usersRef = ref(this.db, `${this.partyName}/${this.password}/users`)
      onValue(usersRef, (snapshot) => {
        const users = snapshot.val()
        const names = Object.keys(users)
        this.users = names.map((name) => {
          return {
            name: name,
            joined: Number(users[name].joined) || 0,
          }
        })
      })
      get(child(dbRef, `${this.partyName}/${this.password}/uuid`))
        .then((snapshot) => {
          if (snapshot.exists()) {
            this.sheetId = snapshot.val()
          }
        })
        .catch((error) => {
          console.error(error)
        })
      const reservesRef = ref(
        this.db,
        `${this.partyName}/${this.password}/reserves/${this.name}`,
      )
      onValue(reservesRef, (snapshot) => {
        if (snapshot.exists()) {
          const mapReserves: MapReserve[] = snapshot.val()
          const userIndex = this.allReserves.findIndex(
            (re) => re.name == this.name,
          )
          if (userIndex >= 0) {
            this.allReserves.splice(userIndex, 1, {
              name: this.name,
              mapReserves,
            })
          } else {
            this.allReserves.push({ name: this.name, mapReserves })
          }
        }
      })
      const entriesRef = ref(
        this.db,
        `${this.partyName}/${this.password}/entries`,
      )
      onValue(entriesRef, (snapshot) => {
        if (snapshot.exists()) {
          const entries = snapshot.val()
          const names = Object.keys(entries)
          // updatedはreservesの変更でしか更新されない
          const updatedNames: string[] = []
          this.entries = names.map((name) => {
            const entry = {
              name: name,
              updated: Number(entries[name].updated) || 0,
              cooltime: Number(entries[name].cooltime) || 0,
              root: entries[name].root || null,
            }
            if (
              !this.entries.find(
                (ent) =>
                  ent.name === name &&
                  ent.updated === Number(entries[name].updated),
              )
            ) {
              updatedNames.push(name)
            }
            return entry
          })
          const dbRef = ref(this.db)
          this.allReserves = this.allReserves
            .filter((res) => names.includes(res.name) || res.name == this.name)
            .filter((res) => typeof res.mapReserves.find === 'function')
          updatedNames.forEach((name) => {
            if (name != this.name) {
              get(
                child(
                  dbRef,
                  `${this.partyName}/${this.password}/reserves/${name}`,
                ),
              )
                .then((snapshot) => {
                  if (snapshot.exists()) {
                    const nativeMapReserves: MapReserve[] = snapshot.val()
                    const mapReserves =
                      typeof nativeMapReserves.find === 'function'
                        ? nativeMapReserves
                        : []
                    const userIndex = this.allReserves.findIndex(
                      (re) => re.name == name,
                    )
                    if (userIndex >= 0) {
                      this.allReserves.splice(userIndex, 1, {
                        name,
                        mapReserves,
                      })
                    } else {
                      this.allReserves.push({ name, mapReserves })
                    }
                  }
                })
                .catch((error) => {
                  console.error(error)
                })
            }
          })
        } else {
          this.entries = []
        }
        this.subscribeRoots()
        const treasureRef = ref(
          this.db,
          `${this.partyName}/${this.password}/treasures`,
        )
        onValue(treasureRef, (snapshot) => {
          if (snapshot.exists()) {
            const data: boolean[] = snapshot.val()
            if (data && data.length === 10) {
              this.treasures = data
            }
          }
        })
        const floorRef = ref(
          this.db,
          `${this.partyName}/${this.password}/floor`,
        )
        this.floor = -99
        onValue(floorRef, (snapshot) => {
          const data: number = snapshot.val() || 0
          if ([1, 2].includes(data - this.floor)) {
            this.floor = data
            this.fireCommands(data)
          } else {
            this.floor = data
          }
        })
        const commandsRef = ref(
          this.db,
          `${this.partyName}/${this.password}/commands`,
        )
        onValue(commandsRef, (snapshot) => {
          if (snapshot.exists()) {
            const data: JoinedCommand[] = snapshot.val()
            if (data && data.length === 10) {
              this.commands = data.map((command) => {
                const {
                  id,
                  name,
                  message,
                  download,
                  sheetName,
                  sheetPass,
                  leverGuardOn,
                  leverGuardOff,
                  shortcutOn,
                  shortcutOff,
                  foundTreasure,
                  floors,
                } = command
                return {
                  id,
                  name,
                  message,
                  download,
                  sheetName,
                  sheetPass,
                  leverGuardOn,
                  leverGuardOff,
                  shortcutOn,
                  shortcutOff,
                  foundTreasure,
                  floors: floors
                    .split(',')
                    .filter((floor) => !!floor)
                    .map(Number),
                }
              })
            }
          }
        })
        const commandTriggerRef = ref(
          this.db,
          `${this.partyName}/${this.password}/commandTrigger`,
        )
        onValue(commandTriggerRef, (snapshot) => {
          if (snapshot.exists()) {
            const data: { seed: string; id: number } = snapshot.val()
            if (!!this.commandSeed && this.commandSeed !== data.seed) {
              this.callCommand(data.id)
            }
            this.commandSeed = data.seed
          }
        })
        const leverGuardRef = ref(
          this.db,
          `${this.partyName}/${this.password}/leverGuard`,
        )
        onValue(leverGuardRef, (snapshot) => {
          if (snapshot.exists()) {
            const data: boolean = snapshot.val()
            this.leverGuard = data
          }
        })
        const shortcutRef = ref(
          this.db,
          `${this.partyName}/${this.password}/shortcut`,
        )
        onValue(shortcutRef, (snapshot) => {
          if (snapshot.exists()) {
            const data: boolean = snapshot.val()
            this.shortcut = data
          }
        })
        const detourRoomRef = ref(
          this.db,
          `${this.partyName}/${this.password}/detourRoom`,
        )
        onValue(detourRoomRef, (snapshot) => {
          if (snapshot.exists()) {
            const data: { row: number; col: number } = snapshot.val()
            const zeroRoom = !data || (data.row === 0 && data.col === 0)
            this.detourRoom = zeroRoom ? null : data
          }
        })
        const invoiceDateRef = ref(
          this.db,
          `${this.partyName}/${this.password}/invoice/date`,
        )
        onValue(invoiceDateRef, (snapshot) => {
          if (snapshot.exists() && Number(snapshot.val())) {
            if (this.invoiceDate !== snapshot.val()) {
              this.invoiceDateChanged = true
            }
            if (this.invoiceDateChanged && this.invoiceNotice) {
              this.invoiceDialog = true
            }
            this.invoiceDate = snapshot.val()
          }
        })
        const itemsRef = ref(
          this.db,
          `${this.partyName}/${this.password}/invoice/items`,
        )
        onValue(itemsRef, (snapshot) => {
          if (snapshot.exists()) {
            const items = snapshot.val() || []
            if (items.length > 0) {
              this.resultItems = items.map(this.mergePrisetPrize)
            }
          }
        })
        const auctionPriceRef = ref(
          this.db,
          `${this.partyName}/${this.password}/invoice/auction`,
        )
        onValue(auctionPriceRef, (snapshot) => {
          if (snapshot.exists()) {
            this.auctionPrice = snapshot.val() || 0
          }
        })
        const invoiceNoticeRef = ref(
          this.db,
          `${this.partyName}/${this.password}/invoice/notice`,
        )
        onValue(invoiceNoticeRef, (snapshot) => {
          if (snapshot.exists()) {
            this.invoiceNotice = snapshot.val()
            if (this.invoiceDateChanged && this.invoiceNotice) {
              this.invoiceDialog = true
              this.invoiceDateChanged = false
            }
          }
        })
        const memberCountRef = ref(
          this.db,
          `${this.partyName}/${this.password}/invoice/memberCount`,
        )
        onValue(memberCountRef, (snapshot) => {
          if (snapshot.exists()) {
            this.memberCount = snapshot.val() || 12
          }
        })
      })
      this.renderKey += 1
    }
    invoiceDialog = false
    invoiceNotice = false
    invoiceDate = 0
    invoiceDateChanged = false
    formatDate(date: Date): string {
      return `${date.getFullYear()}/${('0' + (date.getMonth() + 1)).slice(
        -2,
      )}/${('0' + date.getDate()).slice(-2)} ${('0' + date.getHours()).slice(
        -2,
      )}:${('0' + date.getMinutes()).slice(-2)}`
    }
    get formattedInvoiceDate(): string {
      return this.formatDate(new Date(this.invoiceDate))
    }
    resultItems: Prize[] = []
    memberCount = 12
    auctionPrice = 0
    mergePrisetPrize(prize: Prize): Prize {
      return {
        amount: prize.amount,
        name: prize.name,
        price: prize.price === -1 ? this.preset(prize.name) : prize.price,
        split: prize.split,
      }
    }
    preset(itemName: string): number {
      return (
        this.fixedItemList.find((item) => item.name === itemName)?.price || 0
      )
    }
    fixedItemList: { id: number; name: string; price: number }[] = [
      { id: 7229, name: '銀塊', price: 31000 },
      { id: 7228, name: '金塊', price: 62000 },
      { id: 7230, name: '白金の塊', price: 124000 },
      { id: 969, name: '黄金', price: 124000 },
      { id: 7444, name: '宝箱', price: 186000 },
      { id: 12399, name: '豪華な宝箱', price: 1000000 },
    ]
    updateInvoice() {
      update(ref(this.db, `${this.partyName}/${this.password}/invoice`), {
        items: this.resultItems,
        auction: this.auctionPrice,
        notice: true,
        memberCount: this.memberCount,
      })
    }
    trashInvoice() {
      set(
        ref(this.db, `${this.partyName}/${this.password}/invoice/notice`),
        false,
      )
    }
    get remains(): string[] {
      return this.resultItems
        .map((item) => {
          return {
            name: item.name,
            amount: item.split ? item.amount % this.memberCount : item.amount,
            price: item.price,
            split: item.split,
          }
        })
        .filter((item) => item.amount > 0 && item.price === 0)
        .map((item) => `${item.name} ${item.amount}個`)
    }
    get prizePrice(): number {
      return this.resultItems.reduce(
        (accumulator, item) => accumulator + item.price * item.amount,
        0,
      )
    }
    get perPrize(): { prizes: Prize[]; zeny: number } {
      return {
        prizes: this.resultItems
          .map((item) => {
            return {
              name: item.name,
              amount: item.split
                ? Math.floor(item.amount / this.memberCount)
                : 0,
              price: item.price,
              split: item.split,
            }
          })
          .filter((item) => item.amount > 0 && item.price === 0),
        zeny: Math.floor(
          (this.prizePrice + this.auctionPrice) / this.memberCount,
        ),
      }
    }
    copyPerPrize() {
      navigator.clipboard.writeText(this.perPrize.zeny.toString())
    }
    get formatAuction(): string {
      return this.formatZeny(this.auctionPrice)
    }
    formatZeny(val: number): string {
      if (val && val >= 1000000000) {
        let percent: string = String(Math.floor(val / 10000000))
        percent = percent.slice(0, -2) + '.' + percent.slice(-2, -1)
        if (percent[percent.length] === '0') {
          percent = percent.slice(0, -1)
        }
        return percent + 'Gz'
      } else if (val && val >= 1000000) {
        let percent: string = String(Math.floor(val / 10000))
        percent = percent.slice(0, -2) + '.' + percent.slice(-2, -1)
        if (percent[percent.length] === '0') {
          percent = percent.slice(0, -1)
        }
        return percent + 'Mz'
      } else if (val && val >= 1000) {
        let percent: string = String(Math.floor(val / 10))
        percent = percent.slice(0, -2) + '.' + percent.slice(-2, -1)
        if (percent[percent.length] === '0') {
          percent = percent.slice(0, -1)
        }
        return percent + 'Kz'
      } else {
        return String(val) + 'z'
      }
    }

    async initDatabase() {
      this.sheetId = uuidv4()
      set(ref(this.db, `${this.partyName}/${this.password}`), {
        uuid: this.sheetId,
        users: {
          [this.name]: {
            joined: serverTimestamp() || new Date().getTime(),
          },
        },
        map: this.mapString,
        rooms1: this.rooms1,
        rooms2: this.rooms2,
        rooms3: this.rooms3,
        rooms4: this.rooms4,
        rooms5: this.rooms5,
      })
      set(ref(this.db, `${this.partyName}/${this.password}/version`), 2)
      set(ref(this.db, `uuid/${this.sheetId}`), {
        partyName: this.partyName,
        password: this.password,
      })
      set(
        ref(this.db, `${this.partyName}/${this.password}/treasures`),
        Array(10).fill(false),
      )
      set(ref(this.db, `${this.partyName}/${this.password}/floor`), 0)
      set(ref(this.db, `${this.partyName}/${this.password}/leverGuard`), false)
      set(ref(this.db, `${this.partyName}/${this.password}/shortcut`), false)
      const joinedCommands: JoinedCommand[] = [
        0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
      ].map((id) => {
        return {
          id,
          name: '',
          message: '',
          download: false,
          sheetName: '',
          sheetPass: '',
          leverGuardOn: false,
          leverGuardOff: false,
          shortcutOn: false,
          shortcutOff: false,
          foundTreasure: false,
          floors: '',
        }
      })
      set(
        ref(this.db, `${this.partyName}/${this.password}/commands`),
        joinedCommands,
      )
      set(ref(this.db, `${this.partyName}/${this.password}/version`), 2)
      set(ref(this.db, `${this.partyName}/${this.password}/resetTime`), 2)
      this.commandSeed = 'initialized'
      this.joined = true
      await set(
        ref(this.db, `${this.partyName}/${this.password}/resettrigger`),
        {
          time: serverTimestamp() || new Date().getTime(),
          reset: false,
          name: this.name,
        },
      )
      const svTime = await get(
        ref(this.db, `${this.partyName}/${this.password}/resettrigger`),
      )
      this.mapString = this.fourPreset
      set(
        ref(this.db, `${this.partyName}/${this.password}/map`),
        this.fourPreset,
      )
      this.startListen()
    }

    async joinDatabase() {
      update(ref(this.db, `${this.partyName}/${this.password}/users`), {
        [this.name]: {
          joined: serverTimestamp() || new Date().getTime(),
        },
      })
      const snapshot = await get(
        child(ref(this.db), `${this.partyName}/${this.password}/version`),
      )
      if (!snapshot.exists() || Number(snapshot.val() || 1) < 2) {
        await this.migrate1to2()
      }

      this.joined = true
      await set(
        ref(this.db, `${this.partyName}/${this.password}/resettrigger`),
        {
          time: serverTimestamp() || new Date().getTime(),
          reset: false,
          name: this.name,
        },
      )
      const svTime = await get(
        ref(this.db, `${this.partyName}/${this.password}/resettrigger`),
      )
      if (svTime?.val()?.name === this.name && svTime?.val()?.time) {
        this.timestampDiff = svTime?.val()?.time - new Date().getTime()
      }
      if (this.joinWithEntry) {
        update(
          ref(
            this.db,
            `${this.partyName}/${this.password}/entries/${this.name}`,
          ),
          { cooltime: 0, root: this.previewRoot || 0 },
        )
        this.rootVisibility = false
        this.submitRootVisibility()
      }
      this.startListen()
    }

    createSheet() {
      if (
        this.partyName.includes('/') ||
        this.password.includes('/') ||
        this.name.includes('/')
      ) {
        alert('「/」は使えません')
      } else if (
        this.partyName.length > 1 &&
        this.password.length > 2 &&
        this.name.length > 0
      ) {
        const dbRef = ref(this.db)
        get(child(dbRef, `${this.partyName}/${this.password}`))
          .then((snapshot) => {
            if (snapshot.exists()) {
              alert(
                'すでに同じ設定でシートが作られています。別の名前と合言葉を使ってください。',
              )
            } else {
              this.routeView = false
              this.initDatabase()
            }
          })
          .catch((error) => {
            console.error(error)
          })
      } else {
        alert('最低文字数以上入力してください')
      }
    }

    joinSheet() {
      if (
        this.partyName.length > 0 &&
        this.password.length > 0 &&
        this.name.length > 0
      ) {
        const dbRef = ref(this.db)
        get(child(dbRef, `${this.partyName}/${this.password}`))
          .then((snapshot) => {
            if (snapshot.exists()) {
              this.routeView = false
              this.joinDatabase()
            } else {
              alert(
                'シートが見付かりませんでした。パーティ名もしくは合言葉が間違っています。',
              )
            }
          })
          .catch((error) => {
            console.error(error)
          })
      } else {
        alert('最低文字数以上入力してください')
      }
    }

    async migrate1to2() {
      // const color9to12 = {
      //   color9: { rooms: [{ row: 0, col: 0 }] },
      //   color10: { rooms: [{ row: 0, col: 0 }] },
      //   color11: { rooms: [{ row: 0, col: 0 }] },
      //   color12: { rooms: [{ row: 0, col: 0 }] }
      // }
      // update(ref(this.db, `${this.partyName}/${this.password}/roots/four`), color9to12)
      // update(ref(this.db, `${this.partyName}/${this.password}/roots/five`), color9to12)
      // update(ref(this.db, `${this.partyName}/${this.password}/roots/six`), color9to12)
      // update(ref(this.db, `${this.partyName}/${this.password}/roots/seven`), color9to12)
      // update(ref(this.db, `${this.partyName}/${this.password}/roots/eight`), color9to12)
      set(
        ref(this.db, `${this.partyName}/${this.password}/treasures`),
        Array(10).fill(false),
      )
      set(ref(this.db, `${this.partyName}/${this.password}/floor`), 0)
      set(ref(this.db, `${this.partyName}/${this.password}/leverGuard`), false)
      set(ref(this.db, `${this.partyName}/${this.password}/shortcut`), false)
      const joinedCommands: JoinedCommand[] = [
        0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
      ].map((id) => {
        return {
          id,
          name: '',
          message: '',
          download: false,
          sheetName: '',
          sheetPass: '',
          leverGuardOn: false,
          leverGuardOff: false,
          shortcutOn: false,
          shortcutOff: false,
          foundTreasure: false,
          floors: '',
        }
      })
      set(
        ref(this.db, `${this.partyName}/${this.password}/commands`),
        joinedCommands,
      )
      set(ref(this.db, `${this.partyName}/${this.password}/version`), 2)
      set(ref(this.db, `${this.partyName}/${this.password}/resetTime`), 2)
    }

    // resetSheet() {
    //   this.resetDialog = false
    //   if (this.partyName.length > 0 && this.password.length > 0) {
    //     const dbRef = ref(this.db)
    //     get(child(dbRef, `${this.partyName}/${this.password}`)).then((snapshot) => {
    //       if (snapshot.exists()) {
    //         this.resetRoots()
    //         this.resetReserves()
    //         this.resetEntries()
    //         this.resetUsers()
    //         this.resetRooms()
    //         this.resetMap()
    //         set(ref(this.db, `${this.partyName}/${this.password}/resettrigger`), { time: (serverTimestamp() || new Date().getTime()), reset: true })
    //         set(ref(this.db, `${this.partyName}/${this.password}/version`), 1)
    //       } else {
    //           alert('シートが見付かりませんでした。パーティ名もしくは合言葉が間違っています。')
    //       }
    //     }).catch((error) => {
    //       console.error(error)
    //     })
    //   } else {
    //     alert('最低文字数以上入力してください')
    //   }
    // }

    resetHistory() {
      this.resetDialog = false
      if (this.partyName.length > 0 && this.password.length > 0) {
        const dbRef = ref(this.db)
        get(child(dbRef, `${this.partyName}/${this.password}`))
          .then((snapshot) => {
            if (snapshot.exists()) {
              set(
                ref(this.db, `${this.partyName}/${this.password}/machines`),
                {},
              )
            } else {
              alert(
                'シートが見付かりませんでした。パーティ名もしくは合言葉が間違っています。',
              )
            }
          })
          .catch((error) => {
            console.error(error)
          })
      } else {
        alert('最低文字数以上入力してください')
      }
    }
    resetTreasure() {
      this.resetTreasureDialog = false
      if (this.partyName.length > 0 && this.password.length > 0) {
        const dbRef = ref(this.db)
        get(child(dbRef, `${this.partyName}/${this.password}`))
          .then((snapshot) => {
            if (snapshot.exists()) {
              update(
                ref(this.db, `${this.partyName}/${this.password}/detourRoom`),
                { row: 0, col: 0 },
              )
              set(
                ref(this.db, `${this.partyName}/${this.password}/shortcut`),
                false,
              )
            } else {
              alert(
                'シートが見付かりませんでした。パーティ名もしくは合言葉が間違っています。',
              )
            }
          })
          .catch((error) => {
            console.error(error)
          })
      } else {
        alert('最低文字数以上入力してください')
      }
    }
    get isPresetmap(): boolean {
      return [
        this.fourPreset,
        this.fivePreset,
        this.sixPreset,
        this.sevenPreset,
        this.eightPreset,
      ].includes(this.mapString)
    }
    fourPreset =
      '111111111101000101101111101101000101101111101101000101101111101101000101101111101100010001101111101101000101101111101101000101101111101101000101101111101101000101111111111'
    fivePreset =
      '111111111101010101101010101101010101101010101101010101101010101101010101101010101101010101101111101101010101101010101101010101101010101101010101101010101101010101111111111'
    sixPreset =
      '101010101101010101101010101101010101101010101101010101111111111101010101101010101101010101101010101101010101111111111101010101101010101101010101101010101101010101101010101'
    sevenPreset =
      '101010101101010101101010101101010101111111111000010000111010111101010101101010101101010101101111101101010101111010111000010000111111111101010101101010101101010101101010101'
    eightPreset =
      '111111111100010001101010101101010101111010111101010101101010101101010101101010101101000101101111101101000101111010111101010101101010101101010101101010101100010001111111111'

    four() {
      this.mapString = this.fourPreset
      if (this.joined && this.mapShare) {
        set(
          ref(this.db, `${this.partyName}/${this.password}/map`),
          this.fourPreset,
        )
      }
    }

    five() {
      this.mapString = this.fivePreset
      if (this.joined && this.mapShare) {
        set(
          ref(this.db, `${this.partyName}/${this.password}/map`),
          this.fivePreset,
        )
      }
    }

    six() {
      this.mapString = this.sixPreset
      if (this.joined && this.mapShare) {
        set(
          ref(this.db, `${this.partyName}/${this.password}/map`),
          this.sixPreset,
        )
      }
    }

    seven() {
      this.mapString = this.sevenPreset
      if (this.joined && this.mapShare) {
        set(
          ref(this.db, `${this.partyName}/${this.password}/map`),
          this.sevenPreset,
        )
      }
    }

    eight() {
      this.mapString = this.eightPreset
      if (this.joined && this.mapShare) {
        set(
          ref(this.db, `${this.partyName}/${this.password}/map`),
          this.eightPreset,
        )
      }
    }

    clear() {
      this.dialog = false
      if (this.joined) {
        update(ref(this.db, `${this.partyName}/${this.password}`), {
          rooms1: Array(10).fill(false),
          rooms2: Array(10).fill(false),
          rooms3: Array(10).fill(false),
          rooms4: Array(10).fill(false),
          rooms5: Array(10).fill(false),
          resetTime: serverTimestamp() || new Date().getTime(),
        })
      } else {
        this.rooms1 = Array(10).fill(false)
        this.rooms2 = Array(10).fill(false)
        this.rooms3 = Array(10).fill(false)
        this.rooms4 = Array(10).fill(false)
        this.rooms5 = Array(10).fill(false)
        this.renderKey += 1
      }
    }

    mapString = ''
    textAdded(text: string) {
      let mapString = ''
      if (text) {
        const mapLines = text.match(
          /無謀な探検家 : [1０１２３４５６７８９　]0?[◇―｜■]{9}/g,
        )
        if (mapLines) {
          mapLines.forEach((mapLine: string) => {
            const map = mapLine.match(/(0?[◇―｜■]{9})/)![1]
            map.split('').forEach((obj: string) => {
              switch (obj) {
                case '0':
                  mapString = ''
                  break
                case '◇':
                  mapString += '1'
                  break
                case '｜':
                  mapString += '1'
                  break
                case '―':
                  mapString += '1'
                  break
                case '■':
                  mapString += '0'
                  break
              }
            })
          })
        }
        if (mapString.length == 171) {
          if (this.joined && this.mapShare) {
            set(
              ref(this.db, `${this.partyName}/${this.password}/map`),
              mapString,
            )
            const isPreset = [
              this.fourPreset,
              this.fivePreset,
              this.sixPreset,
              this.sevenPreset,
              this.eightPreset,
            ].includes(mapString)
            if (!isPreset) {
              this.entries.forEach((entry) => {
                set(
                  ref(
                    this.db,
                    `${this.partyName}/${this.password}/reserves/${entry.name}/5`,
                  ),
                  { mapType: 'others', rooms: [{ row: 0, col: 0 }] },
                )
              })
            }
          } else {
            this.mapString = mapString
          }
        }
      }
    }

    // room, pathway, wall
    objectType(row: number, col: number): string {
      const exists = this.mapString[(row - 1) * 9 + (col - 1)] == '1'
      const isRoom = (row - 1) % 2 == 0 && (col - 1) % 2 == 0
      if (exists) {
        return isRoom ? 'room' : 'pathway'
      } else {
        return 'wall'
      }
    }

    roomNumber(row: number, col: number): number {
      return 10 * Math.floor(col / 2) + (10 - Math.floor(row / 2))
    }

    toggleNazori() {
      this.nazori = !this.nazori
      this.saveCookie('infinitynazori', this.nazori ? 'nazorion' : 'nazorioff')
    }
    toggleYomiage() {
      this.yomiage = !this.yomiage
      this.saveCookie(
        'infinityyomiage',
        this.yomiage ? 'yomiageon' : 'yomiageoff',
      )
    }
    rootVisibility = true
    submitRootVisibility() {
      this.saveCookie(
        'infinityRootVisibility',
        this.rootVisibility ? 'visible' : 'hidden',
      )
    }
    mapShare = true
    toggleMapShare() {
      this.mapShare = !this.mapShare
      if (this.mapShare) {
        const dbRef = ref(this.db)
        get(child(dbRef, `${this.partyName}/${this.password}/map`))
          .then((snapshot) => {
            if (snapshot.exists()) {
              const data: string = snapshot.val()
              this.mapString = data
            }
          })
          .catch((error) => {
            console.error(error)
          })
      }
    }
    saveCookie(key: string, value: string) {
      Cookies.set(key, value, {
        path: '/',
        expires: 180,
      })
    }
  }
  export interface Entry {
    name: string
    cooltime: number
    updated: number
    root?: number
  }
  export interface Reserve {
    name: string
    mapReserves: MapReserve[]
  }
  export interface MapReserve {
    mapType: string
    rooms: Room[]
  }
  export interface Room {
    row: number
    col: number
  }
  export interface Root {
    color: string
    rooms: Room[]
  }
  interface JoinedCommand {
    id: number
    name: string
    message: string
    download: boolean
    sheetName: string
    sheetPass: string
    leverGuardOn: boolean
    leverGuardOff: boolean
    shortcutOn: boolean
    shortcutOff: boolean
    foundTreasure: boolean
    floors: string
  }
  interface Command {
    id: number
    name: string
    message: string
    download: boolean
    sheetName: string
    sheetPass: string
    leverGuardOn: boolean
    leverGuardOff: boolean
    shortcutOn: boolean
    shortcutOff: boolean
    foundTreasure: boolean
    floors: number[]
  }
  interface Action {
    title: string
    color: string
    action: () => void
  }
  interface Information {
    title: string
    content: string
    actions: Action[]
  }
</script>

<style lang="scss" scoped>
  .infinity-container {
    margin: -12px;
    padding: 12px;
    &.danger {
      background-color: #fff0f0;
    }
  }
  .notselected {
    opacity: 0.3;
  }
  .floor-input {
    width: 35px;
    &::-webkit-outer-spin-button,
    ::-webkit-inner-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
  }
  .warp-outer {
    display: none;
  }
  .map-container {
    border: 2px solid black;
  }
  .capture-container {
    background-color: white;
  }
  .capture-info {
    white-space: nowrap;
    word-break: keep-all;
    color: black;
    width: 100%;
    min-width: 230px;
    font-size: 0.8em;
    background-repeat: repeat;
    background-image: url('/pattern.png');
    padding: 4px;
    display: flex;
    flex-direction: column;
    div {
      display: flex;
      flex-direction: row-reverse;
      align-items: center;
      justify-content: space-between;
    }
  }
  .obj-room {
    background-color: lightgray;
    &.clicking {
      background-color: #bbbbbb;
    }
    > .room-number {
      margin-top: -3px;
      margin-left: 2px;
      font-size: 0.9rem;
    }
    &.warp {
      font-weight: 700;
      color: crimson;
      > .warp-outer {
        user-select: none;
        pointer-events: none;
        display: block;
        position: absolute;
        top: -5px;
        left: 15px;
        z-index: 1;
        &.preview {
          left: 0;
          top: 5px;
        }
      }
    }
  }
  .overlay {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    margin: auto;
    width: 100%;
    height: 100%;
  }
  .selecting-room {
    border: 1px solid red;
  }
  .obj-pathway {
    background-color: lightgray;
    &.clicking {
      background-color: #bbbbbb;
    }
    pointer-events: none;
  }
  .obj-wall {
    background-color: #333333;
    &.clicking {
      background-color: black;
    }
    pointer-events: none;
  }
  .width-full {
    width: 6vh;
    min-width: 36px;
    max-width: 54px;
    &.obj-pathway {
      border-top: 1px solid white;
      border-bottom: 1px solid white;
    }
    &.preview {
      width: 3vh;
      min-width: 21px;
      max-width: 27px;
    }
  }
  .width-half {
    width: 2vh;
    min-width: 12px;
    max-width: 18px;
    &.preview {
      width: 1vh;
      min-width: 7px;
      max-width: 9px;
    }
  }
  .height-full {
    height: 6vh;
    min-height: 36px;
    max-height: 54px;
    &.obj-pathway {
      border-left: 1px solid white;
      border-right: 1px solid white;
    }
    &.preview {
      height: 3vh;
      min-height: 21px;
      max-height: 27px;
    }
  }
  .height-half {
    height: 2vh;
    min-height: 12px;
    max-height: 18px;
    &.preview {
      height: 1vh;
      min-height: 7px;
      max-height: 9px;
    }
  }
  input[type='checkbox'].checker {
    width: 60%;
    height: 60%;
    margin-bottom: 1px;
  }
  input[type='checkbox'].active {
    width: 25px;
    height: 25px;
  }
  .dangerTreasure {
    color: #c71585;
    font-weight: bold;
    input[type='checkbox'].active {
      width: 30px;
      height: 30px;
    }
  }
  .commandline {
    width: min(300px, 100vw);
    > div {
      margin: 4px 0;
    }
    .commandname {
      width: 200px;
      text-overflow: ellipsis;
      white-space: nowrap;
      overflow: hidden;
    }
  }
  .vanish-if-sp {
    display: none !important;
  }
  .lever-guard {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 10;
    i {
      font-size: 120px !important;
      opacity: 0.4;
    }
  }
  .shortcut-cover {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 3;
    background-color: black;
    opacity: 0.4;
  }
  .in-shortcut {
    z-index: 4;
    > .room-number {
      font-weight: 700;
    }
  }
  .treasure-room::after {
    content: '📦';
    font-size: 30px;
    z-index: 5;
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 125, 125, 0.7);
  }
  @media (min-width: 400px) {
    .vanish-if-sp {
      display: flex !important;
    }
  }
  input {
    padding: 0 3px;
    border-radius: 5px;
    border: 1px rgba(0, 0, 0, 0.42) solid;
  }
  .input-amount {
    width: 65px;
  }
  .input-zeny {
    width: 150px;
  }
  .card-caption {
    font-weight: bold;
    color: rgb(66, 66, 66);
  }
  .main-interface {
    background-color: white;
  }
</style>
