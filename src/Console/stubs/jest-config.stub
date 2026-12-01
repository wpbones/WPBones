/**
 * Jest stays the test runner: since @wordpress/scripts 37, `test-unit-js` runs Vitest and the
 * Jest defaults left the package, so the suite uses the published WordPress preset and Babel
 * transform, the combination @wordpress/scripts' vitest-migration guide documents.
 */
module.exports = {
  preset: '@wordpress/jest-preset-default',
  transform: {
    '\\.[jt]sx?$': ['babel-jest', { presets: ['@wordpress/babel-preset-default'] }],
  },
  testMatch: ['**/__tests__/**/*.{ts,tsx,js,jsx}', '**/*.{test,spec}.{ts,tsx,js,jsx}'],
  moduleDirectories: ['node_modules', 'resources/assets'],
  // A plugin starts with no JavaScript tests: `yarn test` passes until it has some, instead of
  // failing with "No tests found".
  passWithNoTests: true,
};
