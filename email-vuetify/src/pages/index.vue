<template>
<v-container>
  <h1>Mes messages</h1>
  <v-row align="center">
    <v-col><v-text-field v-model="searchString" label="Rechercher"></v-text-field>
</v-col>
    <v-col><v-btn class="mt-2" @click="search">Rechercher</v-btn></v-col>
  </v-row>
  
  <v-list lines="three">
    <v-list-item v-for="mail in mails" :key="mail.id" @click="selectedMail = mail; dialog = true">
      <div>
        <span><b>{{ mail.From.split('<')[0] }}</b></span>
        -
        <span><b>{{ new Date(parseInt(mail.internalDate)).toLocaleString() }}</b></span>
        <br>
        <span>{{ mail.Subject }}</span>
      </div>
    </v-list-item>
  </v-list>
  <v-dialog v-model="dialog">
      <v-card
        max-width="800"
        :text="selectedMail.snippet"
        :title="selectedMail.From"
        :subtitle="selectedMail.Subject"
      >
        <template v-slot:actions>
          <v-btn
            class="ms-auto"
            text="Ok"
            @click="dialog = false"
          ></v-btn>
        </template>
      </v-card>
  </v-dialog>
</v-container>
</template>

<script>
  import mailsJson from '../assets/mails-today.json'
  export default {
    name: 'App',
    data() {
      return {
        mails: mailsJson,
        searchString: "",
        dialog: false,
        selectedMail: null
      }
    },
    methods: {
      search: function() {
        this.mails = mailsJson

        if(this.searchString == '')
          return
        
        this.mails = this.mails.filter(x => x.From.includes(this.searchString) || 
          x.Subject.includes(this.searchString) || x.snippet.includes(this.searchString))
      }
    }
  }
</script>
