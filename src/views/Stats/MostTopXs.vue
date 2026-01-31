<template>
  <div>
    <b-container>
      <b-row v-if="user.weeklyCharts?.weeks?.length">
        <b-col class="px-0 px-sm-3">
          <b-card class="mb-4 mt-3 shadow border-0"
                  :bg-variant="theme === 'light' ? 'white' : 'dark'"
                  :text-variant="theme === 'light' ? 'dark' : 'white'"
                  id="chart">
            <b-card-title>
              {{ $tc('stats.most_top_xs', rank, { number: rank }) }}
            </b-card-title>
            <b-card-body>
              <b-row>
                <b-col order-sm="1" order-md="1" sm="12" md="4" lg="3">
                  <b-input-group class="mb-2">
                    <b-input-group-prepend>
                      <b-btn href="#" variant="danger">
                        {{ $t('chart.top') }}:
                      </b-btn>
                    </b-input-group-prepend>
                    <b-select v-model="rank" name="rank" :options="rankings" required></b-select>
                  </b-input-group>
                  <b-input-group class="mb-3">
                    <b-input-group-prepend>
                      <b-btn href="#" variant="danger">
                        {{ $tc('word.year', 1) }}:
                      </b-btn>
                    </b-input-group-prepend>
                    <b-select v-model="year" name="year" :options="years" required></b-select>
                  </b-input-group>
                </b-col>
                <b-col order-sm="2" order-md="2" sm="12" md="8" lg="9" class="text-right">
                  <b-button-group class="d-sm-flex d-md-block">
                    <b-button variant="danger" :disabled="tp === 'artists'" :to="{ name: 'weekly.stats.most_top_xs', params: { type: 'artists' } }" @click="loadCharts"><font-awesome-icon data-html2canvas-ignore="true" icon="user" /> {{ $tc("word.artist", 2) }}</b-button>
                    <b-button variant="danger" :disabled="tp === 'albums'" :to="{ name: 'weekly.stats.most_top_xs', params: { type: 'albums' } }" @click="loadCharts"><font-awesome-icon data-html2canvas-ignore="true" :icon="['fa', 'compact-disc']" /> {{ $tc("word.album", 2) }}</b-button>
                    <b-button variant="danger" :disabled="tp === 'tracks'" :to="{ name: 'weekly.stats.most_top_xs', params: { type: 'tracks' } }" @click="loadCharts"><font-awesome-icon data-html2canvas-ignore="true" :icon="['fa', 'music']" /> {{ $tc("word.track", 2) }}</b-button>
                  </b-button-group>
                </b-col>
              </b-row>
              <b-table
                  :fields="fields"
                  :items="items"
                  :class="'bg-' + theme + ' chart-table mt-4'"
                  responsive="lg"
                  :dark="theme === 'dark'"
                  :striped="true"
                  :small="true">
                <template #cell(name_artist)="row">
                  <span class="d-block">{{ items[row.index].name }}</span>
                  <span class="d-block sub">{{ items[row.index].artist }}</span>
                </template>
                <template #cell(times)="row">
                  <span class="d-block small">{{ items[row.index].times }}x</span>
                </template>
                <template #cell(actions)="row">
                  <b-button size="sm" variant="outline-primary" @click="viewChartHistory(row.item)">
                    <font-awesome-icon :icon="['fas', 'chart-line']" />
                  </b-button>
                </template>
              </b-table>
            </b-card-body>
          </b-card>
        </b-col>
      </b-row>
      <b-row v-else>
        <b-col>
          <b-card class="mb-4 mt-3 shadow border-0"
                  :bg-variant="theme === 'light' ? 'white' : 'dark'"
                  :text-variant="theme === 'light' ? 'dark' : 'white'"
                  id="chart">
            <b-card-body>{{ $t("messages.require_update") }}</b-card-body>
          </b-card>
        </b-col>
      </b-row>
    </b-container>
    
    <!-- Chart History Modal -->
    <b-modal v-model="showChartModal" size="lg" :title="modalTitle" hide-footer scrollable>
      <div v-if="selectedItem">
        <!-- Chart Runs Grid -->
        <div class="chart-runs-grid mb-4" v-if="chartRuns.length > 0">
          <div class="chart-runs-header">
            <h6>Chart Runs Analysis</h6>
            <small class="text-muted">{{ selectedItem.name }}</small>
          </div>
          <div class="chart-runs-container">
            <div v-for="(run, runIndex) in chartRuns" :key="runIndex" class="chart-run-section">
              <div class="run-header">
                <strong>Run {{ runIndex + 1 }}</strong>
                <small class="text-muted ml-2">
                  {{ run.length }} week{{ run.length > 1 ? 's' : '' }} | 
                  {{ formatDateFull(run[0].date) }} - {{ formatDateFull(run[run.length - 1].date) }}
                </small>
              </div>
              <div class="run-grid">
                <div v-for="(entry, entryIndex) in run" :key="entryIndex" 
                     class="chart-entry"
                     :class="{
                       'first-entry': entryIndex === 0,
                       're-entry': entryIndex > 0 && !isConsecutiveWeek(run, entryIndex)
                     }"
                     :title="getEntryTooltip(entry)">
                  <div class="position" :class="getPositionClass(entry.position)">
                    #{{ entry.position }}
                  </div>
                  <div class="date">{{ formatDateGrid(entry.date) }}</div>
                  <div class="plays">{{ entry.playcount }} plays</div>
                </div>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Detailed Table -->
        <b-table 
          v-if="selectedItem.chartPositions && selectedItem.chartPositions.length > 0"
          :items="selectedItem.chartPositions"
          :fields="chartRunFields"
          responsive="lg"
          :small="true"
          :bordered="true"
          :hover="true"
          class="mt-4">
          
          <template #cell(date)="row">
            {{ formatDateFull(row.item.date) }}
          </template>
          
          <template #cell(position)="row">
            <b-badge v-if="row.item.position === 1" variant="success">#1</b-badge>
            <b-badge v-else-if="row.item.position <= 10" variant="info">#{{ row.item.position }}</b-badge>
            <span v-else>#{{ row.item.position }}</span>
          </template>
          
          <template #cell(playcount)="row">
            {{ formatNumber(row.item.playcount) }}
          </template>
          
          <template #cell(type)="row">
            <span v-if="row.index === 0" class="badge badge-primary">First Entry</span>
            <span v-else-if="isReEntry(selectedItem.chartPositions, row.index)" 
                  class="badge badge-warning">Re-entry</span>
            <span v-else class="badge badge-secondary">Consecutive</span>
          </template>
        </b-table>
        
        <div v-else class="text-center p-4">
          <p class="text-muted">No detailed chart positions available for this item.</p>
        </div>
      </div>
    </b-modal>
  </div>
</template>

<script lang="ts">
import moment from 'moment';
import {Vue} from 'vue-property-decorator';
import { getRankListAtTopX, getUserChartList, getArtistTracks, getArtistAlbums, getListAtRankX } from "@/charts/helpers";

// Font Awesome
import { library } from '@fortawesome/fontawesome-svg-core';
import { faChartLine } from '@fortawesome/free-solid-svg-icons';
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome';

library.add(faChartLine);

export default Vue.extend({
  name: 'MostNumberOnes',
  components: {
    FontAwesomeIcon
  },
  data() {
    const year = moment().format('YYYY');
    return {
      limit: 1,
      rank: 1,
      year: this.$t('word.all_time') + '',
      startYear: year,
      endYear: year,
      loaded: false,
      items: [] as any[],
      rankings: [1],
      tp: '',
      
      // Chart history modal
      showChartModal: false,
      selectedItem: null as any,
      chartRuns: [] as any[],
      chartRunFields: [
        { key: 'date', label: 'Week Ending', sortable: true },
        { key: 'position', label: 'Position', sortable: true, class: 'text-center' },
        { key: 'playcount', label: 'Plays', sortable: true, class: 'text-center' },
        { key: 'type', label: 'Type', sortable: false, class: 'text-center' }
      ],
    };
  },
  computed: {
    user: {
      get(): any {
        return this.$store.getters.getDefaultUser;
      },
      set(newValue: string) {
        this.$store.dispatch('setCurrentUser', newValue);
      },
    },
    startDate(): string {
      return moment(this.$store.getters.getDefaultUser.weeklyCharts.startDate).format('YYYY-MM-DD');
    },
    cardOpen(): { settingsWeek: boolean, updateWeek: boolean, settingsTable: boolean } {
      return this.$store.getters.getCardOpen;
    },
    theme(): string {
      return this.$store.getters.getTheme;
    },
    fields() {
      const baseFields = [
        { key: 'times', label: 'X', class: 'text-center w-5' },
        { key: 'name_artist', label: this.$tc('word.title', 1), class: 'title' },
      ];
      
      // Add actions column if we have items
      if (this.items.length > 0) {
        baseFields.push({ key: 'actions', label: 'Chart History', class: 'text-center w-10' });
      }
      
      return baseFields;
    },
    years() {
      const years = [this.$t('word.all_time')];
      for (let i = parseInt(this.endYear, 10); i >= parseInt(this.startYear, 10); i--) {
        years.push(i.toString());
      }
      return years;
    },
    modalTitle(): string {
      if (!this.selectedItem) return 'Chart History';
      return `Chart History: ${this.selectedItem.name}`;
    },
  },
  watch: {
    rank(newValue: number) {
      this.loadCharts();
    },
    year(newValue: number) {
      this.loadCharts();
    },
  },
  methods: {
    setRankings() {
      this.rankings = [1];
      for (let i = 2; i <= this.limit; i++) {
        this.rankings.push(i);
      }
    },
    
    loadCharts() {
      const weeks = getUserChartList(this.user, 'week');
      this.limit = weeks && weeks[0].limit ? weeks[0].limit : 1;
      this.startYear = weeks && weeks[0].start ? moment(weeks[0].start).format('YYYY') : this.endYear;
      this.setRankings();
      if (!this.loaded || this.rank > this.limit) {
        this.loaded = true;
        this.rank = this.limit;
      }
      if (weeks.length > 0) {
        const type = this.$route.params.type || 'artists';
        this.tp = type;
        this.items = getRankListAtTopX(weeks, type, this.rank, this.year);
      }
    },
    
    // Chart history methods
    formatDateFull(dateString: string): string {
      if (!dateString) return '-';
      return moment(dateString).format('MMMM D, YYYY');
    },
    
    formatDateGrid(dateString: string): string {
      if (!dateString) return '-';
      return moment(dateString).format('MMM D');
    },
    
    formatNumber(num: number): string {
      return num.toLocaleString();
    },
    
    getPositionClass(position: number): string {
      if (position === 1) return 'position-1';
      if (position <= 10) return 'position-top-10';
      return 'position-other';
    },
    
    isConsecutiveWeek(run: any[], index: number): boolean {
      if (index === 0) return true;
      
      const currentDate = moment(run[index].date);
      const prevDate = moment(run[index - 1].date);
      const daysDiff = currentDate.diff(prevDate, 'days');
      
      return daysDiff <= 8; // Within a week
    },
    
    isReEntry(chartPositions: any[], index: number): boolean {
      if (index === 0) return false;
      
      const currentDate = moment(chartPositions[index].date);
      const prevDate = moment(chartPositions[index - 1].date);
      const daysDiff = currentDate.diff(prevDate, 'days');
      
      return daysDiff > 8; // More than a week gap
    },
    
    getEntryTooltip(entry: any): string {
      return `Week #${entry.chartIndex || ''}\nPosition: #${entry.position}\nPlays: ${entry.playcount}\nDate: ${this.formatDateFull(entry.date)}`;
    },
    
    async viewChartHistory(item: any) {
      this.selectedItem = item;
      this.showChartModal = true;
      
      // Get detailed chart positions for this item
      try {
        const weeks = getUserChartList(this.user, 'week');
        const type = this.$route.params.type || 'artists';
        
        // Use getListAtRankX to get all chart positions for this item
        const allPositions = getListAtRankX(weeks, type, this.rank, this.year);
        
        // Filter for this specific item
        let chartPositions = [];
        
        if (type === 'artists') {
          chartPositions = allPositions.filter((pos: any) => pos.name === item.name);
        } else {
          chartPositions = allPositions.filter((pos: any) => 
            pos.name === item.name && pos.artist === item.artist
          );
        }
        
        // Add chart positions to the item
        this.selectedItem.chartPositions = chartPositions.map((pos: any) => ({
          date: pos.week_end,
          position: pos.rank || this.rank,
          playcount: pos.playcount,
          chartIndex: pos.week
        }));
        
        // Generate chart runs
        this.generateChartRuns(this.selectedItem.chartPositions);
        
      } catch (error) {
        console.error('Error loading chart history:', error);
        this.selectedItem.chartPositions = [];
        this.chartRuns = [];
      }
    },
    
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
        
        console.log('Chart runs generated:', this.chartRuns);
      } else {
        this.chartRuns = [];
      }
    },
    
    // Navigate to artist detail page (for artists only)
    viewArtistDetails(artistName: string) {
      if (this.tp === 'artists') {
        try {
          const encodedName = encodeURIComponent(artistName);
          this.$router.push({
            name: 'artist.detail',
            params: { artistName: encodedName }
          });
        } catch (error) {
          console.error('Error navigating to artist detail:', error);
        }
      }
    },
  },
  mounted() {
    this.loadCharts();
  },
});
</script>

<style scoped>
.smaller {
  font-size: 0.8rem;
}

/* Chart History Modal Styles */
.chart-runs-grid {
  background: #f8f9fa;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 20px;
}

.chart-runs-header {
  margin-bottom: 15px;
  border-bottom: 2px solid #dee2e6;
  padding-bottom: 10px;
}

.chart-runs-header h6 {
  margin-bottom: 5px;
}

.chart-runs-container {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.chart-run-section {
  background: white;
  border-radius: 6px;
  padding: 15px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.run-header {
  display: flex;
  align-items: center;
  margin-bottom: 10px;
  padding-bottom: 8px;
  border-bottom: 1px solid #e9ecef;
}

.run-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
  gap: 10px;
}

.chart-entry {
  background: #fff;
  border: 1px solid #dee2e6;
  border-radius: 4px;
  padding: 10px;
  text-align: center;
  transition: all 0.2s ease;
}

.chart-entry:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
}

.chart-entry.first-entry {
  border: 2px solid #28a745;
  background-color: rgba(40, 167, 69, 0.05);
}

.chart-entry.re-entry {
  border: 2px solid #ffc107;
  background-color: rgba(255, 193, 7, 0.05);
}

.position {
  font-size: 1.2rem;
  font-weight: bold;
  margin-bottom: 5px;
}

.position.position-1 {
  color: #28a745;
}

.position.position-top-10 {
  color: #007bff;
}

.position.position-other {
  color: #6c757d;
}

.date {
  font-size: 0.85rem;
  color: #495057;
  margin-bottom: 3px;
}

.plays {
  font-size: 0.75rem;
  color: #6c757d;
}

/* Responsive styles */
@media (max-width: 768px) {
  .run-grid {
    grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
  }
  
  .run-header {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .run-header small {
    margin-left: 0;
    margin-top: 5px;
  }
}

@media (max-width: 576px) {
  .run-grid {
    grid-template-columns: repeat(auto-fill, minmax(80px, 1fr));
  }
  
  .chart-entry {
    padding: 8px 5px;
  }
  
  .position {
    font-size: 1rem;
  }
  
  .date {
    font-size: 0.75rem;
  }
  
  .plays {
    font-size: 0.7rem;
  }
}

/* Table column widths */
.w-5 {
  width: 5%;
}

.w-10 {
  width: 10%;
}

.title {
  width: 85%;
}
</style>