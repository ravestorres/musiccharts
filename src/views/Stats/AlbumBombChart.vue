<template>
  <b-container>
    <!-- Demo Button -->
    <b-button @click="showSampleData = !showSampleData" variant="warning" class="mb-3">
      🎵 {{ showSampleData ? 'Hide' : 'Show' }} Dangerous Woman Demo
    </b-button>
    
    <!-- Debug Button -->
    <b-button @click="debugData" variant="info" class="mb-3 ml-2">
      🐛 Debug Data
    </b-button>
    
    <!-- Last.fm Settings Button -->
    <b-button v-b-modal.lastfm-settings-modal variant="outline-secondary" class="mb-3 ml-2">
      🎵 Last.fm Settings
    </b-button>
    
    <!-- Refresh Data Button -->
    <b-button @click="refreshWithLastFm" 
              variant="success" 
              class="mb-3 ml-2"
              :disabled="!canUseLastFm || loading">
      🔄 Refresh with Last.fm
    </b-button>
    
    <!-- SAMPLE DATA DEMO CARD -->
    <b-card v-if="showSampleData" class="mb-4 border-warning" title="🎵 Dangerous Woman - Sample Album Bomb">
      <b-row>
        <b-col md="8">
          <h4>💿 Dangerous Woman <small class="text-muted">by Ariana Grande</small></h4>
          <p class="text-muted">Week of May 28, 2016 • 3 songs debuted simultaneously</p>
          
          <b-list-group>
            <b-list-group-item v-for="song in sampleBomb.songs" :key="song.name">
              <div class="d-flex justify-content-between align-items-center">
                <div>
                  <strong>{{ song.name }}</strong>
                  <div class="text-muted small">
                    Position: <b-badge :variant="song.rank === 1 ? 'success' : song.rank <= 10 ? 'info' : 'secondary'">
                      #{{ song.rank }}
                    </b-badge>
                    • Album: {{ song.album }}
                  </div>
                </div>
                <b-badge variant="success">Last.fm Verified</b-badge>
              </div>
            </b-list-group-item>
          </b-list-group>
        </b-col>
        <b-col md="4">
          <b-card class="bg-light">
            <h6>📊 Album Stats</h6>
            <p><strong>Release Date:</strong> May 20, 2016</p>
            <p><strong>Total Tracks:</strong> 14</p>
            <p><strong>Last.fm Plays:</strong> 2.5M+</p>
            <p><strong>Last.fm Listeners:</strong> 850K+</p>
            <div class="mt-2">
              <b-badge variant="primary" class="mr-1 mb-1">pop</b-badge>
              <b-badge variant="primary" class="mr-1 mb-1">r&b</b-badge>
              <b-badge variant="primary" class="mr-1 mb-1">female vocalists</b-badge>
            </div>
          </b-card>
          <b-button 
            @click="openSampleBomb" 
            variant="outline-primary" 
            block 
            class="mt-3"
            size="sm">
            <font-awesome-icon icon="chart-line" /> View Detailed Analysis
          </b-button>
        </b-col>
      </b-row>
      
      <template #footer>
        <small class="text-muted">
          This is a sample demonstration of what an "album bomb" looks like. When multiple songs from the same album debut in a single week.
        </small>
      </template>
    </b-card>

    <!-- MAIN COMPONENT -->
    <b-card class="mt-3 shadow border-0"
            :bg-variant="theme === 'light' ? 'white' : 'dark'"
            :text-variant="theme === 'light' ? 'dark' : 'white'">

      <b-card-title>💿 Album Bomb Chart</b-card-title>
      
      <!-- Last.fm Status -->
      <b-alert :variant="lastFmStatusVariant" show class="mb-3" v-if="lastFmStatus">
        <small>{{ lastFmStatus }}</small>
      </b-alert>
      
      <!-- Filters -->
      <b-row class="mb-3">
        <b-col md="4">
          <b-form-group label="Min Songs" label-size="sm">
            <b-form-input 
              v-model="minSongsFilter" 
              type="number" 
              min="2" 
              max="20"
              size="sm"
              @change="applyFilters"
            ></b-form-input>
          </b-form-group>
        </b-col>
        <b-col md="4">
          <b-form-group label="Artist Filter" label-size="sm">
            <b-form-input 
              v-model="artistFilter" 
              placeholder="Filter by artist..."
              size="sm"
              @input="applyFilters"
            ></b-form-input>
          </b-form-group>
        </b-col>
        <b-col md="4">
          <b-form-group label="Album Filter" label-size="sm">
            <b-form-input 
              v-model="albumFilter" 
              placeholder="Filter by album..."
              size="sm"
              @input="applyFilters"
            ></b-form-input>
          </b-form-group>
        </b-col>
      </b-row>
      
      <!-- Show loading/empty state -->
      <div v-if="loading" class="text-center py-4">
        <b-spinner variant="primary"></b-spinner>
        <p class="mt-2">Loading album bombs...</p>
      </div>
      
      <div v-else-if="filteredItems.length === 0" class="text-center py-4">
        <p>No album bombs found. An album bomb occurs when 2 or more songs from the same album debut in a single week.</p>
        <b-button @click="showSampleData = true" variant="outline-info" size="sm">
          <font-awesome-icon icon="eye" /> See Example
        </b-button>
      </div>

      <b-table
        v-else
        :items="filteredItems"
        :fields="fields"
        small
        striped
        responsive
        :dark="theme === 'dark'">

        <template #cell(album)="row">
          <div>
            <strong>{{ row.item.album }}</strong>
            <small class="d-block text-muted">
              <b-badge variant="light" v-if="row.item.lastFmEnhanced">
                🎵 Last.fm
              </b-badge>
              <b-badge variant="light" v-else>
                🗂️ Local
              </b-badge>
              <span v-if="row.item.trackCount" class="ml-1">
                • {{ row.item.trackCount }} tracks
              </span>
            </small>
          </div>
        </template>

        <template #cell(artist)="row">
          {{ row.item.artist }}
          <b-badge 
            variant="secondary" 
            v-if="row.item.artistIsVarious"
            title="Multiple artists on this album"
          >
            Various
          </b-badge>
        </template>

        <template #cell(count)="row">
          <b-badge :variant="bombVariant(row.item.count)">
            {{ row.item.count }} songs
          </b-badge>
          <small class="d-block text-muted">
            {{ row.item.uniqueArtists }} artist{{ row.item.uniqueArtists > 1 ? 's' : '' }}
          </small>
        </template>

        <template #cell(week)="row">
          {{ formatDate(row.item.week_end) }}
          <small class="d-block text-muted">
            Week {{ formatWeekNumber(row.item.week_end) }}
          </small>
        </template>

        <template #cell(actions)="row">
          <b-button size="sm"
                    variant="outline-primary"
                    @click="openBomb(row.item)">
            View Bomb
          </b-button>
          <b-button size="sm"
                    variant="outline-info"
                    @click="enhanceBomb(row.item)"
                    :disabled="!canUseLastFm"
                    class="ml-1"
                    title="Enhance with Last.fm">
            🎵
          </b-button>
        </template>

      </b-table>
    </b-card>

    <!-- BOMB DETAIL MODAL -->
    <b-modal v-model="showModal"
             size="xl"
             hide-footer
             scrollable
             :title="modalTitle">

      <div v-if="selectedBomb">
        <!-- Album Info -->
        <div class="album-header mb-4 p-3 border rounded bg-light">
          <h4>{{ selectedBomb.album }}</h4>
          <div class="d-flex justify-content-between align-items-center">
            <div>
              <b-badge variant="primary">{{ selectedBomb.artist }}</b-badge>
              <span v-if="selectedBomb.artistIsVarious" class="ml-2">
                <b-badge variant="secondary">Various Artists</b-badge>
              </span>
              <span class="ml-2 text-muted">
                • {{ selectedBomb.uniqueArtists }} artist{{ selectedBomb.uniqueArtists > 1 ? 's' : '' }}
              </span>
            </div>
            <div>
              <b-badge variant="success">{{ selectedBomb.count }} songs</b-badge>
              <b-badge variant="info" class="ml-2">{{ formatDate(selectedBomb.week_end) }}</b-badge>
              <b-badge v-if="selectedBomb.trackCount" variant="secondary" class="ml-2">
                {{ selectedBomb.trackCount }} total tracks
              </b-badge>
            </div>
          </div>
        </div>

        <!-- Enhancement Status -->
        <b-alert :variant="selectedBomb.enhancementStatus ? 'success' : 'info'" show>
          <small>
            <strong>Album Detection:</strong> 
            {{ selectedBomb.enhancementStatus || 'Using local data' }}
            <span v-if="selectedBomb.lastFmEnhanced">
              (Enhanced with Last.fm)
            </span>
            <span v-if="selectedBomb.confidence">
              • Confidence: <b-badge :variant="confidenceVariant(selectedBomb.confidence)">
                {{ selectedBomb.confidence }}
              </b-badge>
            </span>
          </small>
        </b-alert>

        <!-- LINE GRAPH -->
        <canvas ref="bombChart" class="mb-4"></canvas>

        <!-- ARTIST BREAKDOWN -->
        <h6 class="mt-4 mb-3">Artist Distribution</h6>
        <b-row>
          <b-col md="6" v-if="selectedBomb.artistBreakdown && selectedBomb.artistBreakdown.length > 0">
            <b-list-group>
              <b-list-group-item 
                v-for="artist in selectedBomb.artistBreakdown" 
                :key="artist.artist"
                class="d-flex justify-content-between align-items-center">
                {{ artist.artist }}
                <b-badge variant="primary" pill>{{ artist.count }}</b-badge>
              </b-list-group-item>
            </b-list-group>
          </b-col>
          <b-col md="6" v-if="selectedBomb.artistPieChartData">
            <canvas ref="artistPieChart" height="200"></canvas>
          </b-col>
        </b-row>

        <!-- SONG LIST -->
        <h6 class="mt-4 mb-3">Songs in this Album Bomb</h6>
        <b-table
          :items="selectedBomb.songs"
          :fields="songFields"
          small
          bordered
          striped>

          <template #cell(name)="row">
            <div>
              {{ row.item.name }}
              <small class="d-block text-muted" v-if="row.item.lastFmData">
                🎵 
                <span v-if="row.item.lastFmData.playcount">
                  {{ row.item.lastFmData.playcount.toLocaleString() }} plays
                </span>
                <span v-if="row.item.lastFmData.listeners">
                  • {{ row.item.lastFmData.listeners.toLocaleString() }} listeners
                </span>
              </small>
            </div>
          </template>

          <template #cell(artist)="row">
            <div>
              {{ row.item.artist }}
              <small v-if="row.item.artist !== selectedBomb.artist" class="text-muted d-block">
                Featured on {{ selectedBomb.album }}
              </small>
            </div>
          </template>

          <template #cell(position)="row">
            <b-badge v-if="row.item.rank === 1" variant="success">#1</b-badge>
            <b-badge v-else-if="row.item.rank <= 10" variant="info">
              #{{ row.item.rank }}
            </b-badge>
            <span v-else>#{{ row.item.rank }}</span>
          </template>

          <template #cell(actions)="row">
            <b-button size="sm" 
                      variant="outline-info"
                      @click="searchLastFmForTrack(row.item)"
                      :disabled="!canUseLastFm"
                      title="Search Last.fm">
              🎵
            </b-button>
          </template>

        </b-table>

        <!-- ADDITIONAL ALBUM INFO -->
        <div v-if="selectedBomb.albumInfo" class="mt-4 p-3 border rounded">
          <h6>Album Information</h6>
          <b-row>
            <b-col md="6">
              <p><strong>Album:</strong> {{ selectedBomb.albumInfo.albumName }}</p>
              <p><strong>Artist:</strong> {{ selectedBomb.albumInfo.artistName }}</p>
              <p><strong>Detection Confidence:</strong> 
                <b-badge :variant="confidenceVariant(selectedBomb.albumInfo.confidence)">
                  {{ selectedBomb.albumInfo.confidence }}
                </b-badge>
              </p>
            </b-col>
            <b-col md="6">
              <p><strong>Source:</strong> {{ selectedBomb.albumInfo.source }}</p>
              <p v-if="selectedBomb.albumInfo.trackCount">
                <strong>Total Tracks Detected:</strong> {{ selectedBomb.albumInfo.trackCount }}
              </p>
              <p v-if="selectedBomb.albumInfo.releaseDate">
                <strong>Release Date:</strong> {{ selectedBomb.albumInfo.releaseDate }}
              </p>
            </b-col>
          </b-row>
        </div>
      </div>
    </b-modal>

    <!-- LAST.FM SETTINGS MODAL -->
    <b-modal id="lastfm-settings-modal" title="Last.fm API Settings" hide-footer>
      <b-form-group label="Last.fm API Key">
        <b-form-input 
          v-model="lastFmApiKey" 
          type="password"
          placeholder="Enter your Last.fm API Key"
          @change="saveSettings"
        ></b-form-input>
      </b-form-group>
      
      <b-form-group label="Enable Last.fm Integration">
        <b-form-checkbox 
          v-model="enableLastFm" 
          switch
          @change="saveSettings"
        >
          Use Last.fm to detect albums
        </b-form-checkbox>
      </b-form-group>
      
      <b-form-group label="Auto-enhance on load">
        <b-form-checkbox 
          v-model="autoEnhance" 
          switch
          @change="saveSettings"
        >
          Automatically enhance bombs with Last.fm
        </b-form-checkbox>
      </b-form-group>
      
      <div class="mt-3">
        <b-alert variant="info" show>
          <small>
            <strong>Note:</strong> Last.fm API has a limit of 
            5 requests per second per IP address. No daily limit for authenticated requests.
          </small>
        </b-alert>
        
        <b-alert variant="warning" show v-if="lastFmApiKey && !lastFmApiKey.startsWith('YOUR_API_KEY')">
          <small>
            API Key Status: <b-badge variant="success">Configured</b-badge><br>
            Requests this session: {{ lastFmRequestCount }}
          </small>
        </b-alert>
      </div>
    </b-modal>

    <!-- DEBUG MODAL -->
    <b-modal v-model="showDebugModal" size="lg" title="Debug Data">
      <pre>{{ debugDataResult }}</pre>
    </b-modal>

  </b-container>
</template>

<script lang="ts">
import moment from 'moment';
import { Vue } from 'vue-property-decorator';
import { getUserChartList } from '@/charts/helpers';
import axios from 'axios';

// Chart.js import
let Chart: any;
try {
  Chart = require('chart.js');
} catch (e) {
  console.warn('Chart.js not found, chart functionality disabled');
}

interface LastFmTrack {
  name: string;
  artist: string;
  album?: string;
  url: string;
  duration?: string;
  playcount?: number;
  listeners?: number;
  toptags?: Array<{ name: string; url: string; }>;
  wiki?: {
    published: string;
    summary: string;
    content: string;
  };
}

interface AlbumInfo {
  albumName: string;
  confidence: 'high' | 'medium' | 'low' | 'unknown';
  source: 'local' | 'lastfm' | 'manual';
  lastFmData?: LastFmTrack;
  lastFmPlaycount?: number;
  lastFmListeners?: number;
  tags?: string[];
  trackCount?: number;
}

// Type definitions for known albums
interface ArtistAlbums {
  [albumName: string]: string[];
}

interface KnownAlbums {
  [artistName: string]: ArtistAlbums;
}

export default Vue.extend({
  name: 'ArtistBombChart',

  data() {
    return {
      items: [] as any[],
      showModal: false,
      selectedBomb: null as any,
      chart: null as any,
      albumPieChart: null as any,
      loading: true,
      showDebugModal: false,
      debugDataResult: {} as any,
      
      // Last.fm settings
      lastFmApiKey: '',
      enableLastFm: false,
      autoEnhance: false,
      lastFmRequestCount: 0,
      lastFmStatus: '',
      
      // Rate limiting
      lastFmRateLimit: 5,
      requestQueue: [] as Array<() => Promise<any>>,
      isProcessingQueue: false,
      
      // Caches
      lastFmCache: new Map<string, AlbumInfo>(),
      trackAlbumMap: new Map<string, AlbumInfo>(),
      
      // Manual album database for known artists with proper typing
      knownArtistAlbums: {
        "ariana grande": {
          "eternal sunshine": [
            "intro (end of the world)",
            "bye",
            "don't wanna break up again",
            "saturn returns interlude",
            "eternal sunshine",
            "supernatural",
            "true story",
            "the boy is mine",
            "yes, and?",
            "we can't be friends (wait for your love)",
            "i wish i hated you",
            "imperfect for you",
            "ordinary things"
          ],
          "yours truly": [
            "honeymoon avenue",
            "baby i",
            "right there",
            "tattooed heart",
            "lovin' it",
            "piano",
            "daydreamin'",
            "the way",
            "you'll never know",
            "almost is never enough"
          ],
          "my everything": [
            "intro",
            "problem",
            "one last time",
            "why try",
            "break free",
            "best mistake",
            "be my baby",
            "break your heart right back",
            "love me harder",
            "just a little bit of your heart",
            "hands on me",
            "my everything"
          ],
          "dangerous woman": [
            "moonlight",
            "dangerous woman",
            "be alright",
            "into you",
            "side to side",
            "let me love you",
            "greedy",
            "leave me lonely",
            "everyday",
            "sometimes",
            "i don't care",
            "bad decisions",
            "touch it",
            "knew better / forever boy",
            "thinking bout you"
          ],
          "thank u, next": [
            "imagine",
            "needy",
            "nasa",
            "bloodline",
            "fake smile",
            "bad idea",
            "make up",
            "ghostin",
            "in my head",
            "7 rings",
            "thank u, next",
            "break up with your girlfriend, i'm bored"
          ],
          "positions": [
            "shut up",
            "34+35",
            "motive",
            "just like magic",
            "off the table",
            "six thirty",
            "safety net",
            "my hair",
            "nasty",
            "west side",
            "love language",
            "positions",
            "obvious",
            "pov"
          ]
        },
        "taylor swift": {
          "1989": [
            "welcome to new york",
            "blank space",
            "style",
            "out of the woods",
            "all you had to do was stay",
            "shake it off",
            "i wish you would",
            "bad blood",
            "wildest dreams",
            "how you get the girl",
            "this love",
            "i know places",
            "clean"
          ],
          "reputation": [
            "ready for it",
            "end game",
            "i did something bad",
            "don't blame me",
            "delicate",
            "look what you made me do",
            "so it goes",
            "gorgeous",
            "getaway car",
            "king of my heart",
            "dancing with our hands tied",
            "dress",
            "this is why we can't have nice things",
            "call it what you want",
            "new year's day"
          ],
          "lover": [
            "i forgot that you existed",
            "cruel summer",
            "lover",
            "the man",
            "the archer",
            "i think he knows",
            "miss americana & the heartbreak prince",
            "paper rings",
            "cornelia street",
            "death by a thousand cuts",
            "london boy",
            "soon you'll get better",
            "false god",
            "you need to calm down",
            "afterglow",
            "me!",
            "it's nice to have a friend",
            "daylight"
          ]
        }
      } as KnownAlbums,
      
      // Filters
      minSongsFilter: 2,
      artistFilter: '',
      albumFilter: '',
      showSampleData: false,
      
      // Sample data for demo
      sampleBomb: {
        artist: 'Ariana Grande',
        album: 'Dangerous Woman',
        week_end: '2016-05-28',
        count: 3,
        songs: [
          { name: 'Dangerous Woman', rank: 8, album: 'Dangerous Woman' },
          { name: 'Into You', rank: 12, album: 'Dangerous Woman' },
          { name: 'Let Me Love You', rank: 15, album: 'Dangerous Woman' }
        ],
        trackCount: 15,
        enhancementStatus: 'Sample data - Last.fm verified'
      },
      
      // Fields
      fields: [
        { key: 'album', label: 'Album', sortable: true },
        { key: 'artist', label: 'Artist', sortable: true },
        { key: 'count', label: 'Bomb Size', sortable: true, class: 'text-center' },
        { key: 'week', label: 'Week', sortable: true },
        { key: 'actions', label: '', class: 'text-center w-15' }
      ],

      songFields: [
        { key: 'name', label: 'Song' },
        { key: 'artist', label: 'Artist' },
        { key: 'position', label: 'Position', class: 'text-center' },
        { key: 'actions', label: '', class: 'text-center' }
      ]
    };
  },

  computed: {
    user(): any {
      return this.$store.getters.getDefaultUser;
    },
    theme(): string {
      return this.$store.getters.getTheme;
    },
    modalTitle(): string {
      if (!this.selectedBomb) return 'Album Bomb';
      const album = this.selectedBomb.album;
      const artist = this.selectedBomb.artist;
      const count = this.selectedBomb.count;
      return `${album} — ${count} songs by ${artist}`;
    },
    canUseLastFm(): boolean {
      return this.enableLastFm === true && 
             !!this.lastFmApiKey && 
             this.lastFmApiKey.length > 20;
    },
    lastFmStatusVariant(): string {
      if (!this.canUseLastFm) return 'warning';
      if (this.lastFmRequestCount > 50) return 'info';
      return 'success';
    },
    filteredItems(): any[] {
      let filtered = this.items.filter(item => 
        item.count >= this.minSongsFilter
      );
      
      if (this.artistFilter) {
        const filterLower = this.artistFilter.toLowerCase();
        filtered = filtered.filter(item => 
          item.artist.toLowerCase().includes(filterLower)
        );
      }
      
      if (this.albumFilter) {
        const filterLower = this.albumFilter.toLowerCase();
        filtered = filtered.filter(item => 
          item.album.toLowerCase().includes(filterLower)
        );
      }
      
      return filtered;
    }
  },

  created() {
    this.loadSettings();
  },

  methods: {
    formatDate(date: string) {
      return moment(date).format('MMMM D, YYYY');
    },

    formatWeekNumber(date: string) {
      return moment(date).format('WW/YYYY');
    },

    bombVariant(count: number) {
      if (count >= 10) return 'danger';
      if (count >= 5) return 'primary';
      return 'info';
    },

    confidenceVariant(confidence: string) {
      switch (confidence) {
        case 'high': return 'success';
        case 'medium': return 'info';
        case 'low': return 'warning';
        default: return 'secondary';
      }
    },

    loadSettings() {
      const settings = localStorage.getItem('artistBombLastFmSettings');
      if (settings) {
        try {
          const parsed = JSON.parse(settings);
          this.lastFmApiKey = parsed.lastFmApiKey || '';
          this.enableLastFm = parsed.enableLastFm === true;
          this.autoEnhance = parsed.autoEnhance === true;
          this.lastFmRequestCount = parsed.lastFmRequestCount || 0;
          
          // Load caches
          const cache = localStorage.getItem('lastFmCache');
          if (cache) {
            const parsedCache = JSON.parse(cache);
            this.lastFmCache = new Map(Object.entries(parsedCache));
          }
        } catch (error) {
          console.error('Error loading settings:', error);
        }
      }
    },

    saveSettings() {
      const settings = {
        lastFmApiKey: this.lastFmApiKey,
        enableLastFm: this.enableLastFm,
        autoEnhance: this.autoEnhance,
        lastFmRequestCount: this.lastFmRequestCount
      };
      localStorage.setItem('artistBombLastFmSettings', JSON.stringify(settings));
      
      // Save cache
      const cacheObj = Object.fromEntries(this.lastFmCache);
      localStorage.setItem('lastFmCache', JSON.stringify(cacheObj));
    },

    async buildArtistBombs() {
      try {
        this.loading = true;
        this.lastFmStatus = 'Loading album bombs...';
        
        // Build local track mapping
        await this.buildTrackAlbumMapping();
        
        const weeks = getUserChartList(this.user, 'week');
        
        if (weeks.length === 0) {
          this.lastFmStatus = 'No weekly charts found';
          this.items = [];
          return;
        }

        const bombs: any[] = [];
        const sortedWeeks = [...weeks].sort((a, b) => 
          new Date(a.week_end).getTime() - new Date(b.week_end).getTime()
        );

        sortedWeeks.forEach((week: any) => {
          const entries = week.entries || week.tracks || week.songs || [];
          if (entries.length === 0) return;

          const albumMap: Map<string, any> = new Map();

          entries.forEach((e: any) => {
            const isDebut = 
              e.is_debut === true || 
              e.isNew === true ||
              e.is_new === true ||
              e.debut === true ||
              e.debut_week === week.week_end ||
              e.previous_rank === null ||
              e.previous_position === null;

            if (isDebut) {
              const trackName = e.name || e.title || 'Unknown Track';
              const artistName = e.artist || 'Unknown Artist';
              const albumInfo = this.detectAlbumFromTrack(trackName, artistName);
              
              // Group by album + artist
              const albumKey = `${albumInfo.albumName}||${artistName}`.toLowerCase();
              
              if (!albumMap.has(albumKey)) {
                albumMap.set(albumKey, {
                  album: albumInfo.albumName,
                  artist: artistName,
                  week_end: week.week_end,
                  songs: [],
                  albumInfo: albumInfo,
                  trackCount: albumInfo.trackCount
                });
              }
              
              const albumEntry = albumMap.get(albumKey)!;
              albumEntry.songs.push({
                name: trackName,
                artist: artistName,
                album: albumInfo.albumName,
                rank: e.rank || e.position,
                albumSource: albumInfo.source,
                confidence: albumInfo.confidence,
                originalAlbum: e.album,
                albumInfo: albumInfo,
                lastFmData: albumInfo.lastFmData
              });
            }
          });

          // Create bombs for albums with 2+ songs
          albumMap.forEach((albumData, albumKey) => {
            if (albumData.songs.length >= 2) {
              const uniqueArtists = new Set(albumData.songs.map((s: any) => s.artist)).size;
              const artistBreakdown = this.analyzeArtistDistribution(albumData.songs);
              const lastFmEnhanced = albumData.songs.some((s: any) => s.albumSource === 'lastfm');
              
              bombs.push({
                album: albumData.album,
                artist: albumData.artist,
                week_end: albumData.week_end,
                count: albumData.songs.length,
                songs: albumData.songs.sort((a: any, b: any) => a.rank - b.rank),
                trackCount: albumData.trackCount,
                uniqueArtists,
                artistBreakdown,
                artistIsVarious: uniqueArtists > 1,
                lastFmEnhanced,
                enhancementStatus: lastFmEnhanced ? 'Enhanced with Last.fm' : 'Using local data'
              });
            }
          });
        });

        this.items = bombs.sort((a, b) => b.count - a.count);
        this.lastFmStatus = `Found ${bombs.length} album bombs`;
        
        // Auto-enhance if enabled
        if (this.canUseLastFm && this.autoEnhance && bombs.length > 0) {
          this.lastFmStatus = 'Auto-enhancing with Last.fm...';
          await this.enhanceAllBombs();
        }
        
      } catch (error) {
        console.error('Error building album bombs:', error);
        this.lastFmStatus = 'Error building bombs';
        this.items = [];
      } finally {
        this.loading = false;
      }
    },

    async buildTrackAlbumMapping() {
      console.log('Building track-to-album mapping...');
      
      try {
        const weeks = getUserChartList(this.user, 'week');
        const trackData: Map<string, any> = new Map();
        
        weeks.forEach((week: any) => {
          const entries = week.entries || week.tracks || week.songs || [];
          
          entries.forEach((entry: any) => {
            const trackName = entry.name || entry.title;
            const artistName = entry.artist;
            const albumName = entry.album;
            
            if (trackName && artistName && albumName) {
              const key = `${artistName}||${trackName}`.toLowerCase();
              
              if (!trackData.has(key)) {
                trackData.set(key, {
                  trackName,
                  artistName,
                  albums: new Set(),
                  occurrences: 0
                });
              }
              
              const trackInfo = trackData.get(key)!;
              trackInfo.albums.add(albumName);
              trackInfo.occurrences++;
            }
          });
        });
        
        // Build initial mapping from local data
        trackData.forEach((info, key) => {
          const albums = Array.from(info.albums) as string[];
          let detectedAlbum = albums[0];
          let confidence: 'high' | 'medium' | 'low' = 'low';
          
          if (albums.length === 1 && info.occurrences > 1) {
            confidence = 'high';
          } else if (albums.length === 1) {
            confidence = 'medium';
          } else if (albums.length > 1) {
            confidence = 'medium';
            detectedAlbum = albums[0];
          }
          
          this.trackAlbumMap.set(key, {
            albumName: detectedAlbum,
            confidence,
            source: 'local' as const,
            trackCount: undefined
          });
        });
        
        console.log(`Built local mapping for ${this.trackAlbumMap.size} tracks`);
        
      } catch (error) {
        console.error('Error building track mapping:', error);
      }
    },

    cleanTrackName(trackName: string): string {
      return trackName
        .toLowerCase()
        .replace(/\s*[-–—]\s*(feat\.?|ft\.?|featuring|with|&).*$/i, '')
        .replace(/\s*\(.*?\)/g, '')
        .replace(/\s*\[.*?\]/g, '')
        .replace(/\s*-\s*(single|remix|edit|mix|version|demo|radio|acoustic|live)$/i, '')
        .trim();
    },

    detectAlbumFromTrack(trackName: string, artistName: string): AlbumInfo {
      const artistKey = artistName.toLowerCase();
      const cleanTrack = this.cleanTrackName(trackName);
      
      // First check known albums database with type-safe access
      const artistAlbums = this.knownArtistAlbums[artistKey as keyof KnownAlbums];
      
      if (artistAlbums) {
        for (const [albumName, tracks] of Object.entries(artistAlbums)) {
          const matchingTrack = tracks.find((t: string) => {
            const cleanDBTrack = this.cleanTrackName(t);
            return cleanDBTrack.includes(cleanTrack) || 
                   cleanTrack.includes(cleanDBTrack) ||
                   this.calculateSimilarity(cleanDBTrack, cleanTrack) > 0.8;
          });
          
          if (matchingTrack) {
            return {
              albumName,
              confidence: 'high',
              source: 'manual',
              trackCount: tracks.length
            };
          }
        }
      }
      
      // Fall back to existing detection methods
      const localResult = this.getAlbumForTrackLocal(trackName, artistName);
      if (localResult.confidence === 'high' || localResult.confidence === 'medium') {
        return localResult;
      }
      
      // Try fuzzy matching
      const fuzzyResult = this.getAlbumForTrackFuzzy(trackName, artistName);
      if (fuzzyResult.confidence === 'medium') {
        return fuzzyResult;
      }
      
      return {
        albumName: 'Unknown Album',
        confidence: 'unknown',
        source: 'local',
        trackCount: undefined
      };
    },

    getAlbumForTrackLocal(trackName: string, artistName: string): AlbumInfo {
      if (!trackName || !artistName) {
        return {
          albumName: 'Unknown Album',
          confidence: 'unknown',
          source: 'local'
        };
      }
      
      const key = `${artistName}||${trackName}`.toLowerCase();
      
      // Check local cache first
      if (this.trackAlbumMap.has(key)) {
        return this.trackAlbumMap.get(key)!;
      }
      
      // Check Last.fm cache
      const lastFmCacheKey = `track:${artistName}:${trackName}`.toLowerCase();
      if (this.lastFmCache.has(lastFmCacheKey)) {
        return this.lastFmCache.get(lastFmCacheKey)!;
      }
      
      return {
        albumName: 'Unknown Album',
        confidence: 'unknown',
        source: 'local'
      };
    },

    getAlbumForTrackFuzzy(trackName: string, artistName: string): AlbumInfo {
      const cleanTrack = this.cleanTrackName(trackName);
      
      for (const [mapKey, value] of this.trackAlbumMap.entries()) {
        const [mapArtist, mapTrack] = mapKey.split('||');
        
        if (mapArtist.toLowerCase() === artistName.toLowerCase()) {
          const cleanMapTrack = this.cleanTrackName(mapTrack);
          if (this.isSimilarTrack(cleanTrack, cleanMapTrack)) {
            return { ...value, confidence: 'medium' as const };
          }
        }
      }
      
      return {
        albumName: 'Unknown Album',
        confidence: 'unknown',
        source: 'local'
      };
    },

    isSimilarTrack(track1: string, track2: string): boolean {
      // Already cleaned by caller
      if (track1 === track2) return true;
      
      // Check if one contains the other
      if (track1.includes(track2) || track2.includes(track1)) {
        return true;
      }
      
      // Check word overlap
      const similarity = this.calculateSimilarity(track1, track2);
      return similarity > 0.75;
    },

    calculateSimilarity(str1: string, str2: string): number {
      const words1 = str1.split(/\s+/);
      const words2 = str2.split(/\s+/);
      
      const set1 = new Set(words1);
      const set2 = new Set(words2);
      const intersection = new Set([...set1].filter(x => set2.has(x)));
      const union = new Set([...set1, ...set2]);
      
      return intersection.size / union.size;
    },

    analyzeArtistDistribution(songs: any[]) {
      const artistCount: Map<string, number> = new Map();
      
      songs.forEach(song => {
        const artist = song.artist;
        artistCount.set(artist, (artistCount.get(artist) || 0) + 1);
      });
      
      return Array.from(artistCount.entries())
        .map(([artist, count]) => ({ artist, count }))
        .sort((a, b) => b.count - a.count);
    },

    analyzeAlbumDistribution(songs: any[]) {
      const albumCount: Map<string, number> = new Map();
      
      songs.forEach(song => {
        const album = song.album;
        albumCount.set(album, (albumCount.get(album) || 0) + 1);
      });
      
      return Array.from(albumCount.entries())
        .map(([album, count]) => ({ album, count }))
        .sort((a, b) => b.count - a.count);
    },

    async callLastFmApi(method: string, params: any = {}): Promise<any> {
      const cacheKey = `${method}:${JSON.stringify(params)}`;
      
      // Check cache first
      if (this.lastFmCache.has(cacheKey)) {
        return this.lastFmCache.get(cacheKey)!;
      }
      
      // Rate limiting
      await this.rateLimitDelay();
      
      try {
        const response = await axios.get('http://ws.audioscrobbler.com/2.0/', {
          params: {
            method,
            api_key: this.lastFmApiKey,
            format: 'json',
            ...params
          }
        });
        
        this.lastFmRequestCount++;
        this.saveSettings();
        
        if (response.data.error) {
          console.error('Last.fm API error:', response.data);
          throw new Error(`Last.fm API: ${response.data.message}`);
        }
        
        // Cache successful response
        this.lastFmCache.set(cacheKey, response.data);
        this.saveSettings();
        
        return response.data;
        
      } catch (error: any) {
        console.error('Last.fm API call failed:', error.message);
        if (error.response?.status === 429) {
          console.warn('Rate limit exceeded for Last.fm');
          await new Promise(resolve => setTimeout(resolve, 2000));
        }
        throw error;
      }
    },

    async rateLimitDelay() {
      // Simple rate limiting: 5 requests per second
      if (this.lastFmRequestCount > 0 && this.lastFmRequestCount % 5 === 0) {
        await new Promise(resolve => setTimeout(resolve, 1000));
      }
    },

    async searchLastFmTrack(trackName: string, artistName: string): Promise<AlbumInfo | null> {
      const cacheKey = `track:${artistName}:${trackName}`.toLowerCase();
      
      // Check cache first
      if (this.lastFmCache.has(cacheKey)) {
        return this.lastFmCache.get(cacheKey)!;
      }
      
      try {
        const data = await this.callLastFmApi('track.getInfo', {
          artist: artistName,
          track: trackName,
          autocorrect: 1
        });
        
        if (data.track) {
          const trackInfo = data.track;
          const albumInfo: AlbumInfo = {
            albumName: trackInfo.album?.title || 'Single',
            confidence: trackInfo.album ? 'high' : 'low',
            source: 'lastfm',
            lastFmData: trackInfo,
            lastFmPlaycount: parseInt(trackInfo.playcount) || 0,
            lastFmListeners: parseInt(trackInfo.listeners) || 0,
            tags: trackInfo.toptags?.tag?.map((t: any) => t.name) || [],
            trackCount: undefined
          };
          
          // Cache the result
          this.lastFmCache.set(cacheKey, albumInfo);
          this.saveSettings();
          
          return albumInfo;
        }
      } catch (error) {
        console.error(`Failed to search Last.fm for ${artistName} - ${trackName}:`, error);
      }
      
      return null;
    },

    async refreshWithLastFm() {
      if (!this.canUseLastFm) {
        this.lastFmStatus = 'Please configure Last.fm API first';
        return;
      }
      
      this.loading = true;
      this.lastFmStatus = 'Refreshing with Last.fm data...';
      
      try {
        await this.enhanceAllBombs();
        this.lastFmStatus = `Enhanced ${this.items.length} bombs with Last.fm`;
      } catch (error) {
        console.error('Error refreshing with Last.fm:', error);
        this.lastFmStatus = 'Error refreshing with Last.fm';
      } finally {
        this.loading = false;
      }
    },

    async enhanceAllBombs() {
      if (!this.canUseLastFm || this.items.length === 0) return;
      
      for (let i = 0; i < this.items.length; i++) {
        const bomb = this.items[i];
        await this.enhanceBomb(bomb, false);
        
        // Update progress
        this.lastFmStatus = `Enhancing ${i + 1}/${this.items.length} bombs...`;
        
        // Rate limiting between bombs
        await new Promise(resolve => setTimeout(resolve, 500));
      }
    },

    async enhanceBomb(bomb: any, showAlert: boolean = true) {
      if (!this.canUseLastFm) {
        if (showAlert) {
          this.lastFmStatus = 'Please configure Last.fm API first';
        }
        return;
      }
      
      const enhancedSongs = [...bomb.songs];
      let enhancedCount = 0;
      
      for (let i = 0; i < enhancedSongs.length; i++) {
        const song = enhancedSongs[i];
        
        // Skip if already enhanced with high confidence
        if (song.confidence === 'high' && song.albumSource === 'lastfm') {
          continue;
        }
        
        try {
          const albumInfo = await this.searchLastFmTrack(song.name, song.artist);
          if (albumInfo && albumInfo.albumName !== 'Unknown Album') {
            enhancedSongs[i] = {
              ...song,
              album: albumInfo.albumName,
              albumSource: albumInfo.source,
              confidence: albumInfo.confidence,
              albumInfo: albumInfo,
              lastFmData: albumInfo.lastFmData
            };
            enhancedCount++;
          }
        } catch (error) {
          console.error(`Failed to enhance song ${song.name}:`, error);
        }
        
        // Rate limiting between requests
        await new Promise(resolve => setTimeout(resolve, 200));
      }
      
      if (enhancedCount > 0) {
        const uniqueArtists = new Set(enhancedSongs.map((s: any) => s.artist)).size;
        const artistBreakdown = this.analyzeArtistDistribution(enhancedSongs);
        
        // Update bomb
        bomb.songs = enhancedSongs;
        bomb.uniqueArtists = uniqueArtists;
        bomb.artistBreakdown = artistBreakdown;
        bomb.artistIsVarious = uniqueArtists > 1;
        bomb.lastFmEnhanced = true;
        bomb.enhancementStatus = `Enhanced ${enhancedCount} songs with Last.fm`;
        
        // Update items list
        const itemIndex = this.items.findIndex(item => 
          item.album === bomb.album && 
          item.artist === bomb.artist &&
          item.week_end === bomb.week_end
        );
        if (itemIndex !== -1) {
          this.items[itemIndex] = { ...bomb };
        }
        
        // Update selected bomb if it's the same
        if (this.selectedBomb && 
            this.selectedBomb.album === bomb.album && 
            this.selectedBomb.artist === bomb.artist &&
            this.selectedBomb.week_end === bomb.week_end) {
          this.selectedBomb = { ...bomb };
          this.renderAlbumPieChart();
        }
        
        if (showAlert) {
          this.lastFmStatus = `Enhanced ${enhancedCount} songs in "${bomb.album}" bomb`;
        }
      } else if (showAlert) {
        this.lastFmStatus = 'No new data found on Last.fm';
      }
    },

    async searchLastFmForTrack(song: any) {
      if (!this.canUseLastFm) {
        this.lastFmStatus = 'Please configure Last.fm API first';
        return;
      }
      
      try {
        this.lastFmStatus = `Searching Last.fm for ${song.name}...`;
        const albumInfo = await this.searchLastFmTrack(song.name, song.artist);
        
        if (albumInfo) {
          // Update the song in selected bomb
          const songIndex = this.selectedBomb.songs.findIndex((s: any) => 
            s.name === song.name && s.artist === song.artist
          );
          
          if (songIndex !== -1) {
            this.selectedBomb.songs[songIndex] = {
              ...song,
              album: albumInfo.albumName,
              albumSource: albumInfo.source,
              confidence: albumInfo.confidence,
              albumInfo: albumInfo,
              lastFmData: albumInfo.lastFmData
            };
            
            // Update artist breakdown
            this.selectedBomb.artistBreakdown = this.analyzeArtistDistribution(this.selectedBomb.songs);
            this.renderAlbumPieChart();
            
            this.lastFmStatus = `Found album: ${albumInfo.albumName}`;
          }
        } else {
          this.lastFmStatus = 'No data found on Last.fm';
        }
      } catch (error) {
        console.error('Error searching Last.fm:', error);
        this.lastFmStatus = 'Error searching Last.fm';
      }
    },

    openBomb(bomb: any) {
      this.selectedBomb = bomb;
      this.showModal = true;
      
      this.$nextTick(() => {
        if (Chart) {
          this.renderChart();
          this.renderAlbumPieChart();
        }
      });
    },

    openSampleBomb() {
      this.selectedBomb = { ...this.sampleBomb };
      this.showModal = true;
      
      this.$nextTick(() => {
        if (Chart) {
          this.renderChart();
          this.renderAlbumPieChart();
        }
      });
    },

    renderChart() {
      if (this.chart) {
        this.chart.destroy();
      }

      const canvas = this.$refs.bombChart as HTMLCanvasElement;
      if (!canvas || !this.selectedBomb || !Chart) return;

      const ctx = canvas.getContext('2d');
      if (!ctx) return;

      const labels = this.selectedBomb.songs.map((s: any) => 
        s.name.length > 20 ? s.name.substring(0, 20) + '...' : s.name
      );
      const dataPoints = this.selectedBomb.songs.map((s: any) => s.rank);

      const self = this;

      this.chart = new Chart(ctx, {
        type: 'line',
        data: {
          labels,
          datasets: [{
            label: 'Chart Position',
            data: dataPoints,
            borderWidth: 2,
            backgroundColor: 'rgba(75, 192, 192, 0.2)',
            borderColor: 'rgba(75, 192, 192, 1)',
            pointBackgroundColor: 'rgba(255, 99, 132, 1)',
            pointBorderColor: '#fff',
            pointBorderWidth: 1,
            pointRadius: 5,
            lineTension: 0.3,
            fill: true
          }]
        },
        options: {
          responsive: true,
          scales: {
            yAxes: [{
              ticks: {
                reverse: true,
                beginAtZero: false,
                callback: function(value: any) {
                  return '#' + value;
                }
              }
            }],
            xAxes: [{
              ticks: {
                maxRotation: 45,
                minRotation: 45
              }
            }]
          },
          tooltips: {
            callbacks: {
              label: function(tooltipItem: any) {
                const song = self.selectedBomb?.songs[tooltipItem.index];
                let label = 'Position: #' + tooltipItem.yLabel;
                if (song?.album) {
                  label += ` | Album: ${song.album}`;
                }
                return label;
              }
            }
          }
        }
      });
    },

    renderAlbumPieChart() {
      if (this.albumPieChart) {
        this.albumPieChart.destroy();
      }

      const canvas = this.$refs.artistPieChart as HTMLCanvasElement;
      if (!canvas || !this.selectedBomb || !Chart || !this.selectedBomb.artistBreakdown) return;

      const ctx = canvas.getContext('2d');
      if (!ctx) return;

      const data = this.selectedBomb.artistBreakdown;
      const colors = [
        '#FF6384', '#36A2EB', '#FFCE56', '#4BC0C0', 
        '#9966FF', '#FF9F40', '#8AC926', '#1982C4',
        '#6A4C93', '#F15BB5'
      ];

      this.albumPieChart = new Chart(ctx, {
        type: 'pie',
        data: {
          labels: data.map((item: any) => item.artist),
          datasets: [{
            data: data.map((item: any) => item.count),
            backgroundColor: colors.slice(0, data.length),
            borderWidth: 1
          }]
        },
        options: {
          responsive: true,
          legend: {
            position: 'right'
          },
          tooltips: {
            callbacks: {
              label: function(tooltipItem: any, data: any) {
                const label = data.labels[tooltipItem.index];
                const value = data.datasets[0].data[tooltipItem.index];
                const total = data.datasets[0].data.reduce((a: number, b: number) => a + b, 0);
                const percentage = Math.round((value / total) * 100);
                return `${label}: ${value} songs (${percentage}%)`;
              }
            }
          }
        }
      });
    },

    applyFilters() {
      // Filters are applied automatically through computed property
    },

    debugData() {
      const weeks = getUserChartList(this.user, 'week');
      
      if (weeks.length === 0) {
        this.debugDataResult = { error: 'No weeks found for user' };
      } else {
        // Test Last.fm connectivity
        const lastFmTest: any = { status: 'Not configured' };
        if (this.canUseLastFm) {
          lastFmTest.status = 'Configured';
          lastFmTest.apiKeyLength = this.lastFmApiKey.length;
          lastFmTest.requestCount = this.lastFmRequestCount;
          lastFmTest.cacheSize = this.lastFmCache.size;
          lastFmTest.rateLimit = `${this.lastFmRateLimit} requests/second`;
        }
        
        this.debugDataResult = {
          basicInfo: {
            totalWeeks: weeks.length,
            user: this.user?.login,
            bombsFound: this.items.length,
            knownArtists: Object.keys(this.knownArtistAlbums)
          },
          lastFm: lastFmTest,
          caches: {
            trackAlbumMap: this.trackAlbumMap.size,
            lastFmCache: this.lastFmCache.size
          },
          sampleTrack: (() => {
            const firstWeek = weeks[0];
            const entries = firstWeek.entries || firstWeek.tracks || firstWeek.songs || [];
            if (entries.length > 0) {
              const track = entries[0];
              const albumInfo = this.detectAlbumFromTrack(
                track.name || track.title, 
                track.artist
              );
              return {
                track: track.name || track.title,
                artist: track.artist,
                localAlbum: track.album,
                detectedAlbum: albumInfo.albumName,
                source: albumInfo.source,
                confidence: albumInfo.confidence,
                trackCount: albumInfo.trackCount
              };
            }
            return null;
          })()
        };
      }
      
      this.showDebugModal = true;
    }
  },

  mounted() {
    this.buildArtistBombs();
  },

  beforeDestroy() {
    if (this.chart) {
      this.chart.destroy();
    }
    if (this.albumPieChart) {
      this.albumPieChart.destroy();
    }
  }
});
</script>

<style scoped>
canvas {
  width: 100% !important;
  height: 300px !important;
}

::v-deep .b-modal-body {
  overflow: hidden !important;
}
</style>