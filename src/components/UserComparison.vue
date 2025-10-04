<template>
    <div>
        <h2>Comparer vos&nbsp;stickers avec les&nbsp;autres</h2>
        <div
            v-for="user in exchangeableUsers"
            :key="user.username"
            class="user-card"
        >
            <h3>{{ user.firstName }} {{ user.lastName }}</h3>
            
            <!--GIVE STICKERS-->
            <div>
                <div class="strong-title">
                    <strong>Stickers que je peux donner :</strong>
                </div>
                <div>
                    <!--if matches-->
                    <span v-if="getCommonStickers(user).length">
                        <span
                            v-for="sticker in getCommonStickers(user)"
                            :key="sticker"
                            class="sticker sticker-give"
                        >
                        {{ sticker }}
                        </span>
                    </span>
                    <!--no matches-->
                    <span v-else>Aucun</span>
                </div>
            </div>

            <!--GET STICKERS-->
            <div>
                <div class="strong-title">
                    <strong>Stickers que je peux recevoir :</strong>
                </div>
                <div>
                    <!--if matches-->
                    <span v-if="getExchangeableStickers(user).length">
                        <span
                            v-for="sticker in getExchangeableStickers(user)"
                            :key="sticker"
                            class="sticker sticker-get"
                        >
                        {{ sticker }}
                        </span>
                    </span>
                    <!--no matches-->
                    <span v-else>Aucun</span>
                </div>
            </div>
        </div>
    </div>
</template>

<script>

    import {users} from "../data.js"

    export default {
        name: "UserComparison", //Vue component name
        data(){
            return {
                //get current user (me)
                me: users.find(u => u.username === "jpquinette"),
            }
        },
        computed:{
            //others
            otherUsers(){
                return users.filter(u => u.username !== "jpquinette")
            },
            //matches
            exchangeableUsers(){
                return this.otherUsers.filter(user =>
                    this.getCommonStickers(user).length || this.getExchangeableStickers(user).length
                )
            }
        },
        methods: {
            //i can give
            getCommonStickers(user){
                const common = this.me.duplicates.filter(d => user.missing.includes(d))
                return [...new Set(common)] //delete duplicated results
            },
            // i can get
            getExchangeableStickers(user){
                const exchangeable = user.duplicates.filter(d => this.me.missing.includes(d))
                return [...new Set(exchangeable)] //delete duplicated results
            }
        }
    }

</script>

<style>
.user-card {
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 16px;
  background-color: #fff;
}

h2 {
  margin: 1em auto;
  /* padding: 0 2em; */
}

h3 {
  color: #111;
  margin-bottom: 8px;
}

strong {
  color: #000;
}

.strong-title {
  margin: 1em 0 0.5em 0;
}

.sticker {
  display: inline-block;
  color: #000;
  padding: 2px 6px;
  margin: 2px;
  border-radius: 4px;
  font-weight: bold;
}

.sticker-give {
  background-color: #efc8c8;
}

.sticker-get {
  background-color: #c9efc8;
}
</style>
