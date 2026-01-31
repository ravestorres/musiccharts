<template>
  <div class="artist-container">
    <!-- Loading State -->
    <div v-if="loading" class="text-center p-5">
      <b-spinner variant="primary" label="Loading..."></b-spinner>
      <p class="mt-2">Loading artist data...</p>
    </div>

    <!-- Error State -->
    <div v-else-if="error" class="alert alert-danger m-3">
      <h5>Error Loading Data</h5>
      <p>{{ error }}</p>
      <b-button @click="loadArtistData" variant="primary" size="sm">
        <font-awesome-icon :icon="['fas', 'redo']" class="mr-1" /> Retry
      </b-button>
    </div>

    <!-- Main Content -->
    <div v-else-if="artistName && hasData">
      <!-- Artist Header with Spotify Picture -->
      <div class="artist-header mb-4 text-center">
        <div class="d-flex align-items-center justify-content-center">
          <!-- Spotify Artist Picture -->
          <div class="artist-picture mr-3">
            <img 
              v-if="artistPicture" 
              :src="artistPicture" 
              :alt="artistName" 
              class="artist-img"
              @error="handleImageError">
            <div v-else class="picture-placeholder">
              <font-awesome-icon :icon="['fas', 'user']" class="fa-3x" />
            </div>
          </div>
          <div>
            <h2 class="mb-1">{{ artistName }}</h2>
            <div v-if="artistAliases.length > 0" class="artist-aliases">
              <small class="text-muted">Also known as: {{ artistAliases.join(', ') }}</small>
            </div>
            <div v-if="spotifyUrl" class="mt-2">
              <small>
                <a :href="spotifyUrl" target="_blank" rel="noopener noreferrer" class="text-success">
                  <font-awesome-icon :icon="['fab', 'spotify']" class="mr-1" />
                  View on Spotify
                </a>
              </small>
            </div>
          </div>
        </div>
      </div>

      <!-- Artist Summary Stats -->
      <div class="artist-summary mb-4 p-3 bg-light rounded">
        <b-row class="text-center">
          <b-col md="3" class="mb-3 mb-md-0">
            <div class="stat-number">{{ artistStats.totalTracks }}</div>
            <div class="stat-label">{{ $tc('word.track', artistStats.totalTracks) }} Charted</div>
          </b-col>
          <b-col md="3" class="mb-3 mb-md-0">
            <div class="stat-number">{{ artistStats.totalAlbums }}</div>
            <div class="stat-label">{{ $tc('word.album', artistStats.totalAlbums) }} Charted</div>
          </b-col>
          <b-col md="3" class="mb-3 mb-md-0">
            <div class="stat-number">{{ artistStats.numberOnes }}</div>
            <div class="stat-label">#1 {{ artistStats.numberOnes === 1 ? 'Track' : 'Tracks' }}</div>
          </b-col>
          <b-col md="3">
            <div class="stat-number">{{ artistStats.isCurrentlyCharting ? 'Yes*' : 'No' }}</div>
            <div class="stat-label">Currently Charting</div>
          </b-col>
        </b-row>
      </div>

      <!-- First & Last Appearance -->
      <b-row class="mb-4">
        <b-col md="6">
          <b-card class="mb-3">
            <div class="d-flex justify-content-between mb-2">
              <span class="text-muted">First Appearance:</span>
              <strong>{{ artistStats.firstChartDate ? formatDateShort(artistStats.firstChartDate) : 'N/A' }}</strong>
            </div>
            <div class="d-flex justify-content-between">
              <span class="text-muted">Last Appearance:</span>
              <strong>{{ artistStats.lastChartDate ? formatDateShort(artistStats.lastChartDate) : 'N/A' }}</strong>
            </div>
          </b-card>
        </b-col>
        <b-col md="6">
          <b-card class="mb-3">
            <div class="d-flex justify-content-between mb-2">
              <span class="text-muted">Total Weeks:</span>
              <strong>{{ artistStats.totalWeeksOnChart }}</strong>
            </div>
            <div class="d-flex justify-content-between">
              <span class="text-muted">Peak Position:</span>
              <strong>#{{ artistStats.peakPosition }}</strong>
            </div>
          </b-card>
        </b-col>
      </b-row>

      <!-- Tabs Navigation -->
      <b-row class="mb-3">
        <b-col>
          <b-nav tabs fill>
            <b-nav-item :active="activeTab === 'tracks'" @click="activeTab = 'tracks'">
              <font-awesome-icon :icon="['fas', 'music']" /> 
              Tracks ({{ tracks.length }})
            </b-nav-item>
            <b-nav-item :active="activeTab === 'albums'" @click="activeTab = 'albums'">
              <font-awesome-icon :icon="['fas', 'compact-disc']" /> 
              Albums ({{ albums.length }})
            </b-nav-item>
          </b-nav>
        </b-col>
      </b-row>

      <!-- Tracks Tab -->
      <b-row v-if="activeTab === 'tracks'">
        <b-col>
          <b-card>
            <b-table 
              :items="tracks"
              :fields="trackFields"
              responsive="lg"
              :small="true"
              :bordered="true"
              :hover="true"
              :striped="true"
              :busy="tracksLoading">
              
              <template #table-busy>
                <div class="text-center text-primary my-2">
                  <b-spinner class="align-middle"></b-spinner>
                  <strong>Loading...</strong>
                </div>
              </template>
              
              <template #cell(index)="row">
                {{ row.index + 1 }}
              </template>
              
              <template #cell(name)="row">
                <div class="d-flex align-items-center">
                  <img 
                    v-if="row.item.spotifyImage" 
                    :src="row.item.spotifyImage" 
                    :alt="row.item.name"
                    class="track-image mr-2"
                    @error="handleTrackImageError(row.item)">
                  <div>
                    <strong>{{ row.item.name }}</strong>
                    <div v-if="row.item.album" class="small text-muted">
                      <font-awesome-icon :icon="['fas', 'compact-disc']" class="mr-1" />
                      {{ row.item.album }}
                    </div>
                  </div>
                </div>
              </template>
              
              <template #cell(peakPosition)="row">
                <div class="peak-container">
                  <b-badge v-if="row.item.peakPosition === 1" variant="success">
                    #1
                    <span v-if="row.item.peakTimes > 1" class="peak-times">
                      (x{{ row.item.peakTimes }})
                    </span>
                  </b-badge>
                  <b-badge v-else-if="row.item.peakPosition <= 10" variant="info">
                    #{{ row.item.peakPosition }}
                    <span v-if="row.item.peakTimes > 1" class="peak-times">
                      (x{{ row.item.peakTimes }})
                    </span>
                  </b-badge>
                  <span v-else>
                    #{{ row.item.peakPosition }}
                    <span v-if="row.item.peakTimes > 1" class="peak-times">
                      (x{{ row.item.peakTimes }})
                    </span>
                  </span>
                </div>
              </template>
              
              <template #cell(weeksOnChart)="row">
                <span class="badge badge-light">
                  {{ row.item.weeksOnChart }}
                  <span v-if="row.item.isCurrentlyCharting" class="text-success">*</span>
                </span>
              </template>
              
              <template #cell(totalPlaycount)="row">
                {{ formatNumber(row.item.totalPlaycount) }}
              </template>
              
              <template #cell(firstSeen)="row">
                {{ formatDateShort(row.item.firstSeen) }}
              </template>
              
              <template #cell(lastSeen)="row">
                {{ formatDateShort(row.item.lastSeen) }}
                <span v-if="row.item.isCurrentlyCharting" class="text-success">*</span>
              </template>
              
              <template #cell(chartIcon)="row">
                <b-button 
                  size="sm" 
                  variant="outline-primary" 
                  @click="viewChartRuns(row.item, 'track')"
                  :title="`View chart history for ${row.item.name}`">
                  <font-awesome-icon :icon="['fas', 'chart-line']" />
                </b-button>
              </template>
            </b-table>
          </b-card>
        </b-col>
      </b-row>

      <!-- Albums Tab -->
      <b-row v-else-if="activeTab === 'albums'">
        <b-col>
          <b-card>
            <b-table 
              :items="albums"
              :fields="albumFields"
              responsive="lg"
              :small="true"
              :bordered="true"
              :hover="true"
              :striped="true"
              :busy="albumsLoading">
              
              <template #table-busy>
                <div class="text-center text-primary my-2">
                  <b-spinner class="align-middle"></b-spinner>
                  <strong>Loading...</strong>
                </div>
              </template>
              
              <template #cell(index)="row">
                {{ row.index + 1 }}
              </template>
              
              <template #cell(name)="row">
                <div class="d-flex align-items-center">
                  <img 
                    v-if="row.item.spotifyImage" 
                    :src="row.item.spotifyImage" 
                    :alt="row.item.name"
                    class="album-image mr-2"
                    @error="handleAlbumImageError(row.item)">
                  <div>
                    <strong>{{ row.item.name }}</strong>
                    <div v-if="row.item.artist" class="small text-muted">
                      <font-awesome-icon :icon="['fas', 'user']" class="mr-1" />
                      {{ row.item.artist }}
                    </div>
                  </div>
                </div>
              </template>
              
              <template #cell(peakPosition)="row">
                <div class="peak-container">
                  <b-badge v-if="row.item.peakPosition === 1" variant="success">
                    #1
                    <span v-if="row.item.peakTimes > 1" class="peak-times">
                      (x{{ row.item.peakTimes }})
                    </span>
                  </b-badge>
                  <b-badge v-else-if="row.item.peakPosition <= 10" variant="info">
                    #{{ row.item.peakPosition }}
                    <span v-if="row.item.peakTimes > 1" class="peak-times">
                      (x{{ row.item.peakTimes }})
                    </span>
                  </b-badge>
                  <span v-else>
                    #{{ row.item.peakPosition }}
                    <span v-if="row.item.peakTimes > 1" class="peak-times">
                      (x{{ row.item.peakTimes }})
                    </span>
                  </span>
                </div>
              </template>
              
              <template #cell(weeksOnChart)="row">
                <span class="badge badge-light">
                  {{ row.item.weeksOnChart }}
                  <span v-if="row.item.isCurrentlyCharting" class="text-success">*</span>
                </span>
              </template>
              
              <template #cell(totalPlaycount)="row">
                {{ formatNumber(row.item.totalPlaycount) }}
              </template>
              
              <template #cell(chartIcon)="row">
                <b-button 
                  size="sm" 
                  variant="outline-primary" 
                  @click="viewChartRuns(row.item, 'album')"
                  :title="`View chart history for ${row.item.name}`">
                  <font-awesome-icon :icon="['fas', 'chart-line']" />
                </b-button>
              </template>
            </b-table>
          </b-card>
        </b-col>
      </b-row>

      <!-- Chart Runs Modal -->
      <b-modal 
        v-model="showChartRunsModal" 
        :title="`Chart History: ${selectedItem?.name}`"
        size="xl"
        hide-footer
        centered>
        
        <div v-if="chartRuns.length > 0" class="chart-runs-modal">
          <!-- UK Charts Style Chart Runs -->
          <div v-for="(run, runIndex) in chartRuns" :key="runIndex" class="chart-run-section mb-4">
            <div class="run-header mb-2">
              <h6 class="mb-0">Run {{ runIndex + 1 }}</h6>
              <small class="text-muted">
                {{ run.length }} week{{ run.length > 1 ? 's' : '' }} | 
                {{ formatDateShort(run[0].date) }} - {{ formatDateShort(run[run.length - 1].date) }}
              </small>
            </div>
            
            <!-- UK Charts Style Grid -->
            <div class="uk-charts-grid">
              <div 
                v-for="(entry, entryIndex) in run" 
                :key="entryIndex" 
                class="uk-chart-entry"
                :class="{
                  'first-week': entryIndex === 0,
                  're-entry': entryIndex > 0 && !isConsecutiveWeek(run, entryIndex),
                  'peak-position': entry.position === selectedItem?.peakPosition
                }">
                <div class="uk-chart-box">
                  <div class="uk-week-label">Week {{ entry.chartIndex }}</div>
                  <div class="uk-position" :class="getUKPositionClass(entry.position)">
                    <span class="position-number">{{ entry.position }}</span>
                    <span class="position-arrow" v-if="entryIndex > 0 && isConsecutiveWeek(run, entryIndex)">
                      <font-awesome-icon 
                        :icon="['fas', getPositionArrow(entry.position, run[entryIndex - 1].position)]" 
                        :class="getArrowClass(entry.position, run[entryIndex - 1].position)" />
                    </span>
                  </div>
                  <div class="uk-date">{{ formatDateGrid(entry.date) }}</div>
                  <div class="uk-playcount">{{ entry.playcount }} plays</div>
                  <!-- Peak indicator in modal -->
                  <div v-if="entry.position === selectedItem?.peakPosition" class="peak-indicator">
                    <small class="text-danger">
                      <font-awesome-icon :icon="['fas', 'crown']" class="mr-1" />
                      Peak
                    </small>
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <!-- Separator for re-entries -->
          <div v-if="chartRuns.length > 1" class="re-entry-separator text-center my-4">
            <span class="text-muted">↓ RE-ENTRY ↓</span>
          </div>
          
          <!-- Summary -->
          <div class="chart-summary mt-4 p-3 bg-light rounded">
            <b-row>
              <b-col md="3">
                <div class="summary-item">
                  <div class="summary-label">Peak Position</div>
                  <div class="summary-value">
                    #{{ selectedItem?.peakPosition }}
                    <span v-if="selectedItem?.peakTimes > 1" class="peak-times-summary">
                      (x{{ selectedItem?.peakTimes }})
                    </span>
                  </div>
                </div>
              </b-col>
              <b-col md="3">
                <div class="summary-item">
                  <div class="summary-label">Total Weeks</div>
                  <div class="summary-value">{{ selectedItem?.weeksOnChart }}</div>
                </div>
              </b-col>
              <b-col md="3">
                <div class="summary-item">
                  <div class="summary-label">Total Plays</div>
                  <div class="summary-value">{{ formatNumber(selectedItem?.totalPlaycount || 0) }}</div>
                </div>
              </b-col>
              <b-col md="3">
                <div class="summary-item">
                  <div class="summary-label">Peak Reached</div>
                  <div class="summary-value">{{ selectedItem?.peakTimes }} time{{ selectedItem?.peakTimes > 1 ? 's' : '' }}</div>
                </div>
              </b-col>
            </b-row>
          </div>
        </div>
        
        <div v-else class="text-center p-4">
          <p class="text-muted">No chart history available.</p>
        </div>
        
        <div class="modal-footer mt-3">
          <b-button variant="secondary" @click="showChartRunsModal = false">Close</b-button>
        </div>
      </b-modal>
    </div>

    <!-- No Data Message -->
    <div v-else-if="artistName && !loading" class="text-center p-5">
      <font-awesome-icon :icon="['fas', 'music']" class="fa-3x text-muted mb-3" />
      <h5>No chart data found for "{{ artistName }}"</h5>
      <p class="text-muted">This artist hasn't charted any tracks or albums yet.</p>
      <b-button variant="primary" @click="$router.push({ name: 'weekly.artists', params: { week: 1 } })">
        <font-awesome-icon :icon="['fas', 'chart-bar']" class="mr-1" />
        Go to Weekly Charts
      </b-button>
    </div>
  </div>
</template>

<script lang="ts">
import { Component, Vue, Watch } from 'vue-property-decorator';
import moment from 'moment';
import axios from 'axios';
import { 
  getArtistTracks, 
  getArtistAlbums
} from '@/charts/helpers';

// Font Awesome
import { library } from '@fortawesome/fontawesome-svg-core';
import { 
  faMusic, faCompactDisc, faRedo, faChartLine, 
  faChartBar, faArrowUp, faArrowDown, faMinus, faUser,
  faCrown
} from '@fortawesome/free-solid-svg-icons';
import { faSpotify } from '@fortawesome/free-brands-svg-icons';
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome';

library.add(faMusic, faCompactDisc, faRedo, faChartLine, faChartBar, faArrowUp, faArrowDown, faMinus, faUser, faCrown, faSpotify);

@Component({
  components: {
    FontAwesomeIcon
  }
})
export default class ArtistDetail extends Vue {
  // State
  loading = false;
  error: string | null = null;
  activeTab = 'tracks';
  tracksLoading = false;
  albumsLoading = false;
  showChartRunsModal = false;
  
  // Spotify Data
  artistPicture: string | null = null;
  spotifyUrl: string | null = null;
  spotifyToken: string | null = null;
  
  // Data
  tracks: any[] = [];
  albums: any[] = [];
  selectedItem: any = null;
  selectedItemType: 'track' | 'album' | null = null;
  chartRuns: any[] = [];
  
  // Table fields
  trackFields = [
    { key: 'index', label: '#', class: 'text-center', sortable: false },
    { key: 'name', label: 'Track Name', sortable: true },
    { key: 'peakPosition', label: 'Peak', sortable: true, class: 'text-center' },
    { key: 'weeksOnChart', label: 'Weeks', sortable: true, class: 'text-center' },
    { key: 'totalPlaycount', label: 'Plays', sortable: true, class: 'text-center' },
    { key: 'firstSeen', label: 'Debut', sortable: true, class: 'text-center' },
    { key: 'lastSeen', label: 'Latest', sortable: true, class: 'text-center' },
    { key: 'chartIcon', label: 'Chart', class: 'text-center', sortable: false }
  ];

  albumFields = [
    { key: 'index', label: '#', class: 'text-center', sortable: false },
    { key: 'name', label: 'Album Name', sortable: true },
    { key: 'peakPosition', label: 'Peak', sortable: true, class: 'text-center' },
    { key: 'weeksOnChart', label: 'Weeks', sortable: true, class: 'text-center' },
    { key: 'totalPlaycount', label: 'Plays', sortable: true, class: 'text-center' },
    { key: 'chartIcon', label: 'Chart', class: 'text-center', sortable: false }
  ];

  // Spotify API Configuration
  private readonly SPOTIFY_CLIENT_ID = 'YOUR_SPOTIFY_CLIENT_ID'; // Replace with your Spotify Client ID
  private readonly SPOTIFY_CLIENT_SECRET = 'YOUR_SPOTIFY_CLIENT_SECRET'; // Replace with your Spotify Client Secret

  // Computed properties
  get artistName(): string {
    const name = this.$route.params.artistName || this.$route.params.name;
    
    if (!name) {
      return '';
    }
    
    try {
      return decodeURIComponent(name.toString());
    } catch (error) {
      return name.toString();
    }
  }

  get hasData(): boolean {
    return this.tracks.length > 0 || this.albums.length > 0;
  }

  get user(): any {
    try {
      let user = null;
      
      if (this.$store && this.$store.state) {
        user = this.$store.state.user || 
               this.$store.state.defaultUser || 
               this.$store.getters?.getDefaultUser;
      }
      
      if (!user) {
        const savedUser = localStorage.getItem('selectedUser');
        if (savedUser) {
          try {
            user = JSON.parse(savedUser);
          } catch (e) {
            console.error('Error parsing saved user:', e);
          }
        }
      }
      
      return user;
    } catch (error) {
      console.error('Error getting user:', error);
      return null;
    }
  }

  get artistStats(): any {
    if (!this.user || !this.artistName || (this.tracks.length === 0 && this.albums.length === 0)) {
      return {
        totalTracks: 0,
        totalAlbums: 0,
        peakPosition: 0,
        totalWeeksOnChart: 0,
        firstChartDate: null,
        lastChartDate: null,
        numberOnes: 0,
        isCurrentlyCharting: false
      };
    }

    let peakPosition = Infinity;
    let totalWeeksOnChart = 0;
    let firstChartDate: string | null = null;
    let lastChartDate: string | null = null;
    let numberOnes = 0;
    let isCurrentlyCharting = false;

    // Process tracks
    this.tracks.forEach(track => {
      if (track.peakPosition < peakPosition) {
        peakPosition = track.peakPosition;
      }
      totalWeeksOnChart += track.weeksOnChart;
      
      if (track.peakPosition === 1) {
        numberOnes++;
      }
      
      if (track.isCurrentlyCharting) {
        isCurrentlyCharting = true;
      }
      
      if (!firstChartDate || new Date(track.firstSeen) < new Date(firstChartDate)) {
        firstChartDate = track.firstSeen;
      }
      if (!lastChartDate || new Date(track.lastSeen) > new Date(lastChartDate)) {
        lastChartDate = track.lastSeen;
      }
    });

    // Process albums
    this.albums.forEach(album => {
      if (album.peakPosition < peakPosition) {
        peakPosition = album.peakPosition;
      }
      totalWeeksOnChart += album.weeksOnChart;
      
      if (album.isCurrentlyCharting) {
        isCurrentlyCharting = true;
      }
      
      if (!firstChartDate || new Date(album.firstSeen) < new Date(firstChartDate)) {
        firstChartDate = album.firstSeen;
      }
      if (!lastChartDate || new Date(album.lastSeen) > new Date(lastChartDate)) {
        lastChartDate = album.lastSeen;
      }
    });

    return {
      totalTracks: this.tracks.length,
      totalAlbums: this.albums.length,
      peakPosition: peakPosition === Infinity ? 0 : peakPosition,
      totalWeeksOnChart,
      firstChartDate,
      lastChartDate,
      numberOnes,
      isCurrentlyCharting
    };
  }

  get artistAliases(): string[] {
    const name = this.artistName.toLowerCase();
    const ARTIST_VARIATIONS: Record<string, string[]> = {
      '소녀시대': ['Girls\' Generation', 'SNSD'],
      'girls generation': ['소녀시대', 'SNSD'],
      'snsd': ['소녀시대', 'Girls\' Generation'],
      'newjeans': ['New Jeans', '뉴진스'],
      '뉴진스': ['NewJeans', 'New Jeans'],
    };
    return ARTIST_VARIATIONS[name] || [];
  }

  // Methods
  formatDate(dateString: string): string {
    if (!dateString) return '-';
    return moment(dateString).format('MMM D, YYYY');
  }

  formatDateFull(dateString: string): string {
    if (!dateString) return '-';
    return moment(dateString).format('MMMM D, YYYY');
  }

  formatDateShort(dateString: string): string {
    if (!dateString) return '-';
    return moment(dateString).format('MMM D, YYYY');
  }

  formatDateGrid(dateString: string): string {
    if (!dateString) return '-';
    return moment(dateString).format('MMM D');
  }

  formatNumber(num: number): string {
    return num.toLocaleString();
  }

  getUKPositionClass(position: number): string {
    if (position === 1) return 'position-1';
    if (position <= 10) return 'position-top-10';
    return 'position-other';
  }

  getPositionArrow(currentPos: number, prevPos: number): string {
    if (currentPos < prevPos) return 'arrow-up'; // Improved position
    if (currentPos > prevPos) return 'arrow-down'; // Worse position
    return 'minus'; // Same position
  }

  getArrowClass(currentPos: number, prevPos: number): string {
    if (currentPos < prevPos) return 'text-success';
    if (currentPos > prevPos) return 'text-danger';
    return 'text-secondary';
  }

  isConsecutiveWeek(run: any[], index: number): boolean {
    if (index === 0) return true;
    
    const currentDate = moment(run[index].date);
    const prevDate = moment(run[index - 1].date);
    const daysDiff = currentDate.diff(prevDate, 'days');
    
    return daysDiff <= 8; // Within a week
  }

  // Calculate how many times an item reached its peak position
  calculatePeakTimes(item: any): number {
    if (!item.chartPositions || item.chartPositions.length === 0) {
      return 0;
    }
    
    let peakTimes = 0;
    const peakPosition = item.peakPosition;
    
    item.chartPositions.forEach((position: any) => {
      if (position.position === peakPosition) {
        peakTimes++;
      }
    });
    
    return peakTimes;
  }

  // View chart runs for track or album
  viewChartRuns(item: any, type: 'track' | 'album'): void {
    this.selectedItem = item;
    this.selectedItemType = type;
    this.generateChartRuns(item.chartPositions);
    this.showChartRunsModal = true;
  }

  // Generate chart runs (UK Charts style)
  generateChartRuns(chartPositions: any[]): void {
    if (chartPositions && chartPositions.length > 0) {
      // Sort positions by date
      const sortedPositions = [...chartPositions].sort((a, b) => 
        new Date(a.date).getTime() - new Date(b.date).getTime()
      );
      
      // Group into runs (consecutive weeks)
      this.chartRuns = [];
      let currentRun: any[] = [];
      
      for (let i = 0; i < sortedPositions.length; i++) {
        const current = sortedPositions[i];
        const prev = i > 0 ? sortedPositions[i - 1] : null;
        
        if (!prev) {
          currentRun.push(current);
          continue;
        }
        
        const currentDate = moment(current.date);
        const prevDate = moment(prev.date);
        const daysDiff = currentDate.diff(prevDate, 'days');
        
        if (daysDiff <= 8) { // Consecutive week
          currentRun.push(current);
        } else { // Re-entry
          if (currentRun.length > 0) {
            this.chartRuns.push([...currentRun]);
          }
          currentRun = [current];
        }
      }
      
      if (currentRun.length > 0) {
        this.chartRuns.push(currentRun);
      }
    } else {
      this.chartRuns = [];
    }
  }

  // Spotify API Methods
  async getSpotifyToken(): Promise<string> {
    // If token exists and is valid, return it
    if (this.spotifyToken) {
      return this.spotifyToken;
    }

    try {
      const response = await axios.post(
        'https://accounts.spotify.com/api/token',
        'grant_type=client_credentials',
        {
          headers: {
            'Content-Type': 'application/x-www-form-urlencoded',
            'Authorization': 'Basic ' + btoa(`${this.SPOTIFY_CLIENT_ID}:${this.SPOTIFY_CLIENT_SECRET}`)
          }
        }
      );
      
      const token = response.data.access_token as string;
      
      if (!token) {
        throw new Error('No access token received from Spotify');
      }
      
      // Store token for future use
      this.spotifyToken = token;
      
      // Return the token
      return token;
      
    } catch (error) {
      console.error('Error getting Spotify token:', error);
      // You might want to handle this more gracefully in production
      throw new Error('Failed to authenticate with Spotify');
    }
  }

  async searchSpotifyArtist(): Promise<void> {
    if (!this.artistName) return;

    try {
      const token = await this.getSpotifyToken();
      const searchQuery = encodeURIComponent(this.artistName);
      
      const response = await axios.get(
        `https://api.spotify.com/v1/search?q=${searchQuery}&type=artist&limit=1`,
        {
          headers: {
            'Authorization': `Bearer ${token}`
          }
        }
      );

      if (response.data.artists.items.length > 0) {
        const artist = response.data.artists.items[0];
        this.artistPicture = artist.images.length > 0 ? artist.images[0].url : null;
        this.spotifyUrl = artist.external_urls.spotify;
        
        // Also fetch track and album images
        await this.fetchTrackAndAlbumImages();
      }
    } catch (error) {
      console.error('Error searching Spotify artist:', error);
      // Don't show error to user, just use placeholder
    }
  }

  async fetchTrackAndAlbumImages(): Promise<void> {
    try {
      const token = await this.getSpotifyToken();
      
      // Fetch track images
      for (const track of this.tracks) {
        const searchQuery = encodeURIComponent(`${track.name} ${this.artistName}`);
        const response = await axios.get(
          `https://api.spotify.com/v1/search?q=${searchQuery}&type=track&limit=1`,
          {
            headers: {
              'Authorization': `Bearer ${token}`
            }
          }
        );
        
        if (response.data.tracks.items.length > 0) {
          const trackData = response.data.tracks.items[0];
          if (trackData.album && trackData.album.images.length > 0) {
            track.spotifyImage = trackData.album.images[2]?.url || trackData.album.images[0]?.url;
          }
        }
      }
      
      // Fetch album images
      for (const album of this.albums) {
        const searchQuery = encodeURIComponent(`${album.name} ${this.artistName}`);
        const response = await axios.get(
          `https://api.spotify.com/v1/search?q=${searchQuery}&type=album&limit=1`,
          {
            headers: {
              'Authorization': `Bearer ${token}`
            }
          }
        );
        
        if (response.data.albums.items.length > 0) {
          const albumData = response.data.albums.items[0];
          if (albumData.images.length > 0) {
            album.spotifyImage = albumData.images[2]?.url || albumData.images[0]?.url;
          }
        }
      }
      
      // Force Vue to update the view
      this.$forceUpdate();
    } catch (error) {
      console.error('Error fetching track/album images:', error);
    }
  }

  // Image error handlers
  handleImageError(): void {
    this.artistPicture = null;
  }

  handleTrackImageError(track: any): void {
    track.spotifyImage = null;
    this.$forceUpdate();
  }

  handleAlbumImageError(album: any): void {
    album.spotifyImage = null;
    this.$forceUpdate();
  }

  // Main data loading
  async loadArtistData(): Promise<void> {
    this.loading = true;
    this.error = null;
    this.tracks = [];
    this.albums = [];
    this.selectedItem = null;
    this.selectedItemType = null;
    this.chartRuns = [];
    this.showChartRunsModal = false;
    this.artistPicture = null;
    this.spotifyUrl = null;

    try {
      if (!this.user) {
        this.error = 'No user selected. Please select a user first.';
        this.loading = false;
        return;
      }

      if (!this.artistName) {
        this.error = 'No artist specified.';
        this.loading = false;
        return;
      }

      if (!this.user.weeklyCharts || !this.user.weeklyCharts.weeks) {
        this.error = 'User has no weekly charts data.';
        this.loading = false;
        return;
      }

      // Load tracks
      this.tracksLoading = true;
      try {
        this.tracks = getArtistTracks(this.user, this.artistName);
        // Add isCurrentlyCharting flag and calculate peak times
        this.tracks.forEach(track => {
          track.isCurrentlyCharting = this.isCurrentlyCharting(track);
          track.peakTimes = this.calculatePeakTimes(track);
        });
      } catch (error: unknown) {
        console.error('Error loading tracks:', error);
        if (error instanceof Error) {
          this.error = `Error loading tracks: ${error.message}`;
        } else {
          this.error = `Error loading tracks: ${String(error)}`;
        }
        this.tracks = [];
      } finally {
        this.tracksLoading = false;
      }

      // Load albums
      this.albumsLoading = true;
      try {
        this.albums = getArtistAlbums(this.user, this.artistName);
        // Add isCurrentlyCharting flag and calculate peak times
        this.albums.forEach(album => {
          album.isCurrentlyCharting = this.isCurrentlyCharting(album);
          album.peakTimes = this.calculatePeakTimes(album);
        });
      } catch (error: unknown) {
        console.error('Error loading albums:', error);
        if (error instanceof Error) {
          this.error = `Error loading albums: ${error.message}`;
        } else {
          this.error = `Error loading albums: ${String(error)}`;
        }
        this.albums = [];
      } finally {
        this.albumsLoading = false;
      }

      // Load Spotify data in background
      this.searchSpotifyArtist().catch(error => {
        console.error('Background Spotify error:', error);
      });

      this.loading = false;

    } catch (error: any) {
      console.error('Error loading artist data:', error);
      this.error = error.message || 'An unexpected error occurred while loading artist data.';
      this.loading = false;
    }
  }

  // Check if item is currently charting (appears in the latest week)
  isCurrentlyCharting(item: any): boolean {
    if (!item.chartPositions || item.chartPositions.length === 0) {
      return false;
    }
    
    // Sort positions by date to get the latest
    const sortedPositions = [...item.chartPositions].sort((a: any, b: any) => 
      new Date(b.date).getTime() - new Date(a.date).getTime()
    );
    
    const latestEntry = sortedPositions[0];
    const latestDate = moment(latestEntry.date);
    const now = moment();
    
    // Consider currently charting if last appearance was within the last 14 days
    return now.diff(latestDate, 'days') <= 14;
  }

  // Lifecycle
  mounted(): void {
    this.loadArtistData();
  }

  @Watch('$route.params.artistName')
  @Watch('$route.params.name')
  onArtistChanged(): void {
    this.selectedItem = null;
    this.selectedItemType = null;
    this.chartRuns = [];
    this.showChartRunsModal = false;
    this.artistPicture = null;
    this.spotifyUrl = null;
    this.loadArtistData();
  }

  @Watch('user')
  onUserChanged(): void {
    if (this.artistName) {
      this.selectedItem = null;
      this.selectedItemType = null;
      this.chartRuns = [];
      this.showChartRunsModal = false;
      this.artistPicture = null;
      this.spotifyUrl = null;
      this.loadArtistData();
    }
  }
}
</script>

<style scoped>
.artist-container {
  font-family: 'Poppins', sans-serif;
}

.artist-header {
  padding-bottom: 15px;
}

.artist-header h2 {
  font-family: 'Poppins', sans-serif;
  font-weight: 600;
  color: #333;
  margin-bottom: 5px;
}

.artist-picture {
  width: 120px;
  height: 120px;
  flex-shrink: 0;
}

.artist-img {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  border: 3px solid #1DB954; /* Spotify green */
}

.picture-placeholder {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  background: linear-gradient(135deg, #1DB954 0%, #191414 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.artist-aliases {
  font-style: italic;
  font-size: 0.9rem;
}

.track-image, .album-image {
  width: 40px;
  height: 40px;
  border-radius: 4px;
  object-fit: cover;
}

.album-image {
  border-radius: 4px;
}

/* Peak position styling */
.peak-container {
  display: inline-flex;
  align-items: center;
  gap: 2px;
}

.peak-times {
  font-size: 0.7rem;
  font-weight: normal;
  opacity: 0.8;
  margin-left: 2px;
}

.peak-times-summary {
  font-size: 0.9rem;
  font-weight: normal;
  color: #6c757d;
  margin-left: 4px;
}

.artist-summary {
  background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
  border: 1px solid #dee2e6;
  font-family: 'Poppins', sans-serif;
}

.stat-number {
  font-size: 2rem;
  font-weight: bold;
  color: #007bff;
  line-height: 1;
  font-family: 'Poppins', sans-serif;
}

.stat-label {
  font-size: 0.85rem;
  color: #6c757d;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-top: 5px;
  font-family: 'Poppins', sans-serif;
  font-weight: 500;
}

/* UK Charts Style */
.uk-charts-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
  gap: 10px;
  margin-top: 10px;
}

.uk-chart-entry {
  position: relative;
}

.uk-chart-box {
  background: white;
  border: 2px solid #dee2e6;
  border-radius: 6px;
  padding: 12px 8px;
  text-align: center;
  transition: all 0.2s ease;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.uk-chart-entry.first-week .uk-chart-box {
  border-color: #28a745;
  background-color: rgba(40, 167, 69, 0.05);
}

.uk-chart-entry.re-entry .uk-chart-box {
  border-color: #ffc107;
  background-color: rgba(255, 193, 7, 0.05);
}

.uk-chart-entry.peak-position .uk-chart-box {
  border-color: #dc3545;
  background-color: rgba(220, 53, 69, 0.05);
}

.uk-week-label {
  font-size: 0.7rem;
  color: #6c757d;
  margin-bottom: 5px;
}

.uk-position {
  margin-bottom: 8px;
  position: relative;
}

.position-number {
  font-size: 1.5rem;
  font-weight: bold;
  color: #333;
}

.uk-position.position-1 .position-number {
  color: #28a745;
}

.uk-position.position-top-10 .position-number {
  color: #007bff;
}

.uk-position.position-other .position-number {
  color: #6c757d;
}

.position-arrow {
  position: absolute;
  right: 5px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 0.8rem;
}

.uk-date {
  font-size: 0.75rem;
  color: #495057;
  margin-bottom: 5px;
}

.uk-playcount {
  font-size: 0.7rem;
  color: #6c757d;
}

.peak-indicator {
  margin-top: 5px;
  font-size: 0.7rem;
}

.re-entry-separator {
  font-size: 0.9rem;
  font-weight: bold;
  letter-spacing: 2px;
}

/* Chart Summary */
.chart-summary {
  border: 1px solid #dee2e6;
}

.summary-item {
  text-align: center;
}

.summary-label {
  font-size: 0.85rem;
  color: #6c757d;
  margin-bottom: 5px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.summary-value {
  font-size: 1.5rem;
  font-weight: bold;
  color: #007bff;
}

/* Table enhancements */
.table td, .table th {
  vertical-align: middle;
}

.table-hover tbody tr:hover {
  background-color: rgba(0, 123, 255, 0.05);
}

/* Badge styles */
.badge-success {
  background-color: #28a745 !important;
}

.badge-info {
  background-color: #17a2b8 !important;
}

.badge-light {
  background-color: #f8f9fa !important;
  color: #495057;
}

/* Spotify link */
a.text-success:hover {
  color: #1DB954 !important;
  text-decoration: underline;
}

/* Modal styles */
.modal-title {
  font-family: 'Poppins', sans-serif;
  font-weight: 600;
}

@media (max-width: 768px) {
  .artist-picture {
    width: 90px;
    height: 90px;
  }
  
  .artist-header h2 {
    font-size: 1.5rem;
  }
  
  .stat-number {
    font-size: 1.5rem;
  }
  
  .uk-charts-grid {
    grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
  }
  
  .position-number {
    font-size: 1.3rem;
  }
  
  .track-image, .album-image {
    width: 30px;
    height: 30px;
  }
  
  .peak-times {
    font-size: 0.6rem;
  }
}

@media (max-width: 576px) {
  .artist-picture {
    width: 70px;
    height: 70px;
    margin-right: 15px !important;
  }
  
  .artist-img {
    border-width: 2px;
  }
  
  .artist-header h2 {
    font-size: 1.3rem;
  }
  
  .uk-charts-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .summary-value {
    font-size: 1.2rem;
  }
  
  .track-image, .album-image {
    width: 25px;
    height: 25px;
    margin-right: 8px !important;
  }
  
  .peak-times {
    font-size: 0.55rem;
  }
}
</style>